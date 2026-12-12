# Data store how-to guides

Short recipes for jobs people actually do with the catalog's store: paging
the right team, sizing an outage, handing a service over, reviewing access,
adding a new kind of infrastructure, reacting to changes. Each one says who
does it, gives the query and its output on the demo seed, and names the
idea from the model that makes it work.

The [tutorial](./tutorial.md) is a guided tour. This page is for when you
have a specific question. For why the store behaves this way, see
[explanation.md](./explanation.md#the-model-in-seven-ideas), and for every
name used here, see [reference.md](./reference.md).

Contents:

- [Before you start](#before-you-start)
- **Everyday questions** (asked through the API, as a user)
  - [Find who to page for a resource](#find-who-to-page-for-a-resource)
  - [Find what an outage will take down](#find-what-an-outage-will-take-down)
  - [List what a team owns, and what it costs](#list-what-a-team-owns-and-what-it-costs)
  - [Find who changed something, and why](#find-who-changed-something-and-why)
- **Changing the map**
  - [Correct a wrong fact](#correct-a-wrong-fact)
  - [Hand a service over temporarily, then give it back](#hand-a-service-over-temporarily-then-give-it-back)
  - [Move a system to another team](#move-a-system-to-another-team)
  - [Give someone access, or take it away](#give-someone-access-or-take-it-away)
- **Keeping the map healthy** (platform team, as the database owner)
  - [Find resources nobody owns](#find-resources-nobody-owns)
  - [Find where sources disagree](#find-where-sources-disagree)
  - [Check that sources are fresh and syncs are not held](#check-that-sources-are-fresh-and-syncs-are-not-held)
  - [Review who can access a resource, and why](#review-who-can-access-a-resource-and-why)
- **Building on the store**
  - [Add a new kind of resource and its source](#add-a-new-kind-of-resource-and-its-source)
  - [React to changes](#react-to-changes)
  - [Give an agent context](#give-an-agent-context)
- [Which entry point answers which question](#which-entry-point-answers-which-question)

---

## Before you start

```
cd demos/data-store
./demo.sh up      # a fresh copy of the seed
./demo.sh psql
```

Recipes come in two voices:

- **As a user**: what the catalog service does on someone's behalf. Switch
  to the API role and name the user. Everything you see is already
  filtered for them:

  ```sql
  set role catalog_data_store_api;
  set catalog.viewer = 'user:alice';
  ```

- **As the platform**: the database owner, which sees every table. Run
  `reset role` to get back to it.

The recipes that change data are safe to try inside `begin; ... rollback;`.
Outputs below are from a fresh seed.

The people in the seed:

| User | Who they are | Team, through which group |
|---|---|---|
| `alice` | staff engineer | Payments, via `eng-payments-leads`, nested in `eng-payments` |
| `bob` | engineer | Payments, via `eng-payments` |
| `carol` | engineer | Search, via `eng-search` |
| `dave` | contractor | Search, via `eng-search` |
| `frank` | platform engineer | Platform; also a platform admin |

---

## Everyday questions

### Find who to page for a resource

*An alert fires on an SQS queue at 3am. Nothing on the queue names a team.*

```sql
set catalog.viewer = 'user:frank';
select o.owner, t.properties->>'slack' as slack, t.properties->>'oncallRota' as rota, o.path
  from api.who_owns('aws_sqs_queue:prod-4711/checkout-events') o
  join api.resource t on t.ref = o.owner;
```

```
     owner     |     slack      |       rota       |                     path
---------------+----------------+------------------+------------------------------------------------
 team:payments | #team-payments | payments-primary | aws_sqs_queue:prod-4711/checkout-events
               |                |                  |   --component--> component:checkout-service
               |                |                  |   --owner--> team:payments
```

You get the team, how to reach it, and the evidence. The queue carried an
AWS tag, `platform:component=checkout-service`, and the component's catalog
file names Payments. Nobody had to write "this queue belongs to Payments"
anywhere.

As `user:carol` the same query returns no rows. AWS kinds are
`owner`-visible, so for someone outside Payments the queue does not exist.
That is deliberate: an incident tool that must route alerts for everyone
should ask as a service principal that is an auditor or admin, not as
whoever is on call.

**The idea:** ownership is [declared at a few points and inherited down
the graph](./explanation.md#3-ownership-is-declared-in-few-places-and-inherited).
Tagging infrastructure with its component is the whole ownership story for
it.

### Find what an outage will take down

*cart-service is degraded. What else is affected, and who should know?*

Walk the graph backwards: everything that depends on it, and everything
that runs as part of whatever depends on it.

```sql
set catalog.viewer = 'user:alice';
with recursive up (ref, depth) as (
  select 'component:cart-service'::text, 0
  union
  select l.from_ref, u.depth + 1
    from up u join api.link l on l.to_ref = u.ref and l.name in ('dependsOn', 'component')
   where u.depth < 4
)
select u.ref, min(u.depth) as hops, r.effective_owners, r.properties->>'tier' as tier
  from up u join api.resource r on r.ref = u.ref
 group by u.ref, r.effective_owners, r.properties->>'tier'
 order by hops, ref;
```

```
                    ref                     | hops | effective_owners |  tier
--------------------------------------------+------+------------------+--------
 component:cart-service                     |    0 | {team:payments}  | tier-2
 component:checkout-service                 |    1 | {team:payments}  | tier-1
 aws_rds_instance:prod-4711/checkout-db     |    2 | {team:payments}  |
 aws_sqs_queue:prod-4711/checkout-events    |    2 | {team:payments}  |
 k8s_workload:prod-eu/checkout/checkout-web |    2 | {team:payments}  |
 repository:github/acme/checkout-service    |    2 | {team:payments}  |
```

A tier-2 service has a tier-1 dependent, so this is a tier-1 incident. The
`effective_owners` column is the notification list.

The query reads `api.link`, so it answers for the person asking. A
dependent they cannot see does not appear, and the walk does not go through
it either. For a complete picture, ask as an auditor.

**The idea:** [everything is a resource and every relationship is a
link](./explanation.md#1-everything-is-a-resource-every-relationship-is-a-link),
so "depends on", "runs on" and "owned by" are walked the same way.

### List what a team owns, and what it costs

*A team lead preparing a quarterly review, or FinOps attributing spend.*

```sql
set catalog.viewer = 'user:alice';
select kind, count(*) as resources,
       sum((properties->>'monthlyCost')::numeric) as monthly_cost
  from api.resource
 where effective_owners @> '{team:payments}' and kind <> 'team'
 group by kind order by kind;
```

```
       kind       | resources | monthly_cost
------------------+-----------+--------------
 aws_rds_instance |         1 |
 aws_sqs_queue    |         1 |
 component        |         2 |         5190
 k8s_workload     |         1 |
 repository       |         1 |
 system           |         1 |
```

`effective_owners` is a stored, indexed array, so this is one index scan,
not a graph walk. Cost comes from `finops` and is sensitive. Run the same
query as `user:carol` and the component rows are still there, because
components are `org`-visible, but `monthly_cost` is empty: she can see what
Payments owns but not what it spends.

**The idea:** [derived state is computed at write
time](./explanation.md#5-derived-state-is-computed-when-facts-change-not-when-they-are-read),
so reads like this are cheap enough for dashboards.

### Find who changed something, and why

*"checkout-service's owner is wrong. Since when?"*

```sql
set catalog.viewer = 'user:alice';
select occurred_at, version, op, actor, diff, reason
  from api.change
 where resource_ref = 'component:checkout-service'
 order by version;
```

```
 version |   op   |   actor   | diff (shortened)                                   | reason
---------+--------+-----------+----------------------------------------------------+------------------------
       1 | create | github    | links: owner +team:payments, system +system:commerce, … |
       2 | owners | github    | effectiveOwners: [] → [team:payments]              | ownership path changed
       3 | update | git       | lifecycle: null → production                       |
       4 | update | pagerduty | oncallRota: null → payments-primary                |
       5 | update | finops    | monthlyCost: null → 4210                           |
```

Every change carries an actor (a source, a user, or the system), a diff and
an optional reason. An `owners` row is not something anyone did directly:
it is the effect of the change before it, logged in the same transaction.
Following `owners` rows back to the change that caused them answers "why
did my access change?".

Viewers who cannot see sensitive values get `"(redacted)"` in their place,
so they learn that the cost changed but not what to.

**The idea:** [every write is an event, and the log is the integration
point](./explanation.md#6-every-write-is-an-event-and-the-log-is-the-integration-point).

---

## Changing the map

### Correct a wrong fact

*Alice notices checkout-service is listed as tier-1 and believes it should
be tier-2.*

```sql
set catalog.viewer = 'user:alice';
select ref from api.update('component:checkout-service', p_properties => '{"tier": "tier-2"}');
```

```
ERROR:  property tier of component is owned by source github: change it there
```

`tier` comes from the repository's catalog file, so the fix belongs there,
in a pull request. A catalog edit would only be overwritten by the next
sync. The error tells you where the fact lives.

Facts with no other home are edited in the catalog itself:

```sql
select ref, properties->>'lifecycle' as lifecycle
  from api.update('component:cart-service',
                  p_properties => '{"lifecycle": "deprecated"}',
                  p_reason     => 'replaced by basket-service');
```

```
          ref           | lifecycle
------------------------+------------
 component:cart-service | deprecated
```

To see which source owns which property, run `select * from
catalog.property_claim` as the platform.

**The idea:** [facts are kept as their sources stated them, and the merged
view is derived](./explanation.md#2-facts-are-kept-as-sources-said-them-the-catalogs-view-is-derived).
The catalog does not fight its sources: each property has one owner, and
edits go to it.

### Hand a service over temporarily, then give it back

*An incident lasts a week. Search covers checkout-service while Payments
is in a planning offsite.*

Changing an owner needs `can_transfer`: a platform admin, or an editor of
the kind.

```sql
set catalog.viewer = 'user:frank';
select ref, effective_owners from api.update('component:checkout-service',
  p_links  => '{"owner": "team:search"}',
  p_reason => 'INC-311: Search covers checkout this week');
```

```
            ref             | effective_owners
----------------------------+------------------
 component:checkout-service | {team:search}
```

GitHub still says Payments, and the store keeps that assertion. It simply
isn't applied while the manual override exists:

```sql
reset role;
select l.to_ref, l.source_id, l.applied
  from catalog.link l join catalog.resource r on r.id = l.from_id
 where r.ref = 'component:checkout-service' and l.name = 'owner';
```

```
    to_ref     | source_id | applied
---------------+-----------+---------
 team:payments | github    | f
 team:search   | manual    | t
```

To give it back, remove the override. GitHub's value applies again, and
nobody has to remember what it was:

```sql
set role catalog_data_store_api;
set catalog.viewer = 'user:frank';
select ref, effective_owners from api.update('component:checkout-service',
  p_links => '{"owner": []}', p_reason => 'INC-311 closed');
```

```
            ref             | effective_owners
----------------------------+------------------
 component:checkout-service | {team:payments}
```

Everything under the component (its database, queue, workload and
repository) moved to Search and back with it. Bob lost and regained access
to them, with no grants touched.

### Move a system to another team

*A reorganisation: the Commerce system moves from Payments to Search.*

```sql
set catalog.viewer = 'user:frank';
select ref, effective_owners from api.update('system:commerce',
  p_links  => '{"owner": "team:search"}',
  p_reason => 'REORG-7: Commerce moves to Search');

reset role;
select resource_ref, op, diff from catalog.change_log
 where reason like 'REORG-7%' order by id;
```

```
      resource_ref      |   op   |                      diff
------------------------+--------+------------------------------------------------------
 system:commerce        | update | {"links": {"owner": {"added": ["team:search"], …}}}
 system:commerce        | owners | {"effectiveOwners": {"to": ["team:search"], "from": ["team:payments"]}}
 component:cart-service | owners | {"effectiveOwners": {"to": ["team:search"], "from": ["team:payments"]}}
```

Only cart-service followed the system. checkout-service is also in
Commerce, but its catalog file names Payments directly, and an explicit
owner beats an inherited one. That is usually what you want. A team that
wrote down its ownership keeps it until it changes its own file. Before a
reorg, run the "what does this team own" query above to see which
resources will move and which won't.

**The idea:** [ownership is declared in few places and
inherited](./explanation.md#3-ownership-is-declared-in-few-places-and-inherited).
The closer a declaration is to the resource, the stronger it is.

### Give someone access, or take it away

*Bob needs to work on a Search service. A contractor's engagement ends.*

There is no grant to write. Access comes from three facts, each owned by a
system that already exists:

| To change | Change it in | Catalog link |
|---|---|---|
| who is in a team | the identity provider group that backs it | `identity_group --members--> user` |
| which groups make up a team | the identity provider or git | `team --backedBy--> identity_group` |
| what a team owns | the resource's catalog file, its tags, or a manual override | `component --owner--> team`, inherited below |

So "give Bob access to search-indexer" is "add Bob to `eng-search`" in
Entra ID. The next delta sync carries it in:

```sql
reset role;
select catalog.ingest('entra-id', 'identity_group', 'eng-search', null, '{}',
                      '{"members": ["user:carol", "user:dave", "user:bob"]}');
select * from authz.user_team where user_ref = 'user:bob';
```

```
 user_ref |   team_ref
----------+---------------
 user:bob | team:payments
 user:bob | team:search
```

Removing someone is the same in reverse. The flattened membership is
rebuilt in the same transaction, so access ends as soon as the sync
commits, not at the next nightly job. The OpenFGA tuples follow through the
outbox.

Two grants are not about teams. Both are links too, written through git,
and both need `can_transfer`:

- **Platform admins and auditors**: `platform:default --admins/auditors--> user | identity_group`.
- **Kind-wide editors** (for example, the DBA team may edit every
  `aws_rds_instance`): an `editors` list on the kind definition.

**The idea:** [access is derived, never
granted](./explanation.md#4-access-is-derived-never-granted-per-resource).

---

## Keeping the map healthy

These run as the database owner. They are reports a platform team runs on
a schedule, or turns into scorecards.

### Find resources nobody owns

```sql
select kind, count(*) as unowned
  from catalog.resource
 where deleted_at is null and effective_owners = '{}'
   and kind not in ('kind', 'source', 'platform', 'user', 'identity_group')
 group by kind order by kind;
```

```
     kind      | unowned
---------------+---------
 aws_sqs_queue |       1
```

That is `legacy-orders-dlq`, which carries no `platform:component` tag. Users
and groups are excluded because the identity provider owns them, and they
are `org`-visible.

Two related reports show ownership that is about to arrive, or is
half-arrived:

```sql
-- links waiting for their target: usually ingestion order, sometimes a typo
select r.ref, l.name, l.to_ref, l.source_id, l.created_at
  from catalog.link l join catalog.resource r on r.id = l.from_id
 where l.to_id is null;

-- placeholders created by a reference that no source has confirmed yet
select ref, created_at from catalog.resource where unmatched and deleted_at is null;
```

A dangling link that is days old is a typo in a tag or label, not a
timing issue. The `created_at` tells you which.

### Find where sources disagree

*FinOps' cost tool also reports a `tier` for checkout-service, and it
differs from GitHub's.*

```sql
select catalog.ingest('finops', 'component', 'checkout-service', null, '{"tier": "tier-3"}');

select r.ref, p.key as property, rs.source_id as says, p.value as their_value,
       r.property_provenance->>p.key as winner, r.properties->p.key as applied
  from catalog.resource_source rs
  join catalog.resource r on r.id = rs.resource_id
  cross join lateral jsonb_each(rs.observed) p
 where r.properties->p.key is distinct from p.value
 order by 1, 2;
```

```
            ref             | property |  says  | their_value | winner | applied
----------------------------+----------+--------+-------------+--------+----------
 component:checkout-service | tier     | finops | "tier-3"    | github | "tier-1"
```

GitHub claims `tier`, so its value applies. The losing value is kept, so
the disagreement is visible rather than silently overwritten. For links,
the equivalent is `select … from catalog.link where not applied`: every
owner some source asserted but which was not applied.

These reports are often the first sign that a mapping is wrong, or that two
teams believe different things about the same service.

### Check that sources are fresh and syncs are not held

```sql
select s.id, s.freshness_slo, max(rs.last_seen_at) as last_seen,
       now() - max(rs.last_seen_at) > s.freshness_slo as breached
  from catalog.source s
  left join catalog.resource_source rs on rs.source_id = s.id
 group by s.id, s.freshness_slo order by s.id;

select id, source_id, started_at, note from catalog.ingestion_run where status = 'held';
```

A breached freshness SLO on `entra-id` matters most: it means membership
changes, and therefore offboarding, are not reaching the catalog. A held run
means a full sync saw far fewer resources than last time. Usually a
credential lost permissions, and the store refused to mark the rest stale.
Fix the credential, or confirm the drop with `catalog.release_run(id, actor)`.
[Tutorial step 7](./tutorial.md#7-a-broken-credential-cannot-delete-the-map)
shows both.

### Review who can access a resource, and why

*A quarterly access review for the production database.*

```sql
select * from authz.access_matrix('aws_rds_instance:prod-4711/checkout-db');
```

```
  user_ref  | can_view | sees_sensitive | can_edit | can_transfer
------------+----------+----------------+----------+--------------
 user:alice | t        | t              | t        | f
 user:bob   | t        | t              | t        | f
 user:carol | f        | f              | f        | f
 user:dave  | f        | f              | f        | f
 user:frank | t        | t              | t        | t
```

To explain a row, follow the chain. The resource's owner and path come from
`api.who_owns`. A person's route into a team is:

```sql
select gu.user_ref, gu.group_ref as via_group, t.ref as team
  from authz.group_user gu
  join catalog.link l on l.to_ref = gu.group_ref and l.name = 'backedBy' and l.applied
  join catalog.resource t on t.id = l.from_id
 where gu.user_ref = 'user:alice';
```

```
  user_ref  |          via_group          |     team
------------+-----------------------------+---------------
 user:alice | identity_group:eng-payments | team:payments
```

Grants that are not about ownership are listed in one place:

```sql
select principal_ref, relation, object_ref from authz.access_grant;
```

```
            principal_ref            | relation |    object_ref
-------------------------------------+----------+------------------
 identity_group:platform-engineering | admin    | platform:default
```

An access review is therefore a review of group membership in the
identity provider, plus this short list. There are no per-resource grants
to audit, because none exist.

---

## Building on the store

### Add a new kind of resource and its source

*The platform starts ingesting GCS buckets.*

Both definitions live in git. The reconciler calls these functions on
merge. You never write a migration.

```sql
select catalog.define_kind('{
  "identifier": "gcp_bucket", "title": "GCS bucket", "staleAfter": "2 days",
  "schema": {"properties": {"location": {"type": "string"}, "publicAccess": {"type": "boolean"}}},
  "sensitive": ["publicAccess"],
  "links": {"component": {"target": "component", "ownership": "inherits"}}}');

select catalog.define_source('{"identifier": "gcp-prod", "connector": "gcp",
  "config": {"project": "acme-prod", "componentLabel": "platform-component"},
  "writes": {"kinds": ["gcp_bucket"],
             "ownsProperties": {"gcp_bucket": ["location", "publicAccess"]}}}');
```

The decisions that matter, in the order you make them:

1. **How does a bucket find its owner?** Here, an `inherits` link to
   `component`, filled from a label. Pick the attachment teams already
   maintain (a tag, a label, a path in a repo). Don't invent a new one.
2. **Who may see it?** `visibility` defaults to `owner`: only the owning
   team, admins and auditors. Use `org` for things everyone should be able
   to find, such as services and teams, and list any `sensitive` properties.
3. **What does this source own?** `ownsProperties` makes `gcp-prod` the
   authority for those fields. Other sources may report them, but they
   lose.
4. **How fast should a missing bucket disappear?** `staleAfter`. Make it
   longer than the source's worst outage.

Then the connector reports buckets, as a full run so that absence can be
detected later:

```sql
select catalog.start_run('gcp-prod', 'full') as run \gset
select catalog.ingest('gcp-prod', 'gcp_bucket', 'acme-prod/search-snapshots', null,
  '{"location": "EU", "publicAccess": false}', '{"component": "component:search-indexer"}', p_run_id => :run);
select catalog.ingest('gcp-prod', 'gcp_bucket', 'acme-prod/tmp-exports', null,
  '{"location": "EU", "publicAccess": true}', '{}', p_run_id => :run);
select catalog.finish_run(:run);

select ref, effective_owners from catalog.resource where kind = 'gcp_bucket';
```

```
                  ref                  | effective_owners
---------------------------------------+------------------
 gcp_bucket:acme-prod/search-snapshots | {team:search}
 gcp_bucket:acme-prod/tmp-exports      | {}
```

The labelled bucket belongs to Search on arrival. Carol can see it, and
its OpenFGA tuples (`resource:gcp_bucket/acme-prod/search-snapshots`,
`owner`, `team:search`) are already in `authz.fga_tuples`. The unlabelled,
public one is now in the unowned report, which is exactly where it should
be.

[How it works](../../demos/data-store/flows.html) shows the rows each step
writes, for this same bucket kind.

### React to changes

*Post to a team's Slack channel when it gains or loses ownership of
something.*

Register a consumer once. It keeps its own offset:

```sql
insert into catalog.consumer (name) values ('slack-ownership');
```

Then loop: poll, act, acknowledge the last row handled.

```sql
select c.tx_id, c.id, c.resource_ref, c.diff->'effectiveOwners' as owners
  from catalog.poll_changes('slack-ownership', 500) c
 where c.op = 'owners';
```

```
 tx_id | id |        resource_ref        |                owners
-------+----+----------------------------+---------------------------------------
 76176 | 37 | team:payments              | {"to": ["team:payments"], "from": []}
 76180 | 53 | component:checkout-service | {"to": ["team:payments"], "from": []}
 …
```

```sql
select catalog.ack_changes('slack-ownership', '<tx_id of last row>', <id of last row>);
```

Some rules make the consumer correct with no extra work:

- **Acknowledge after acting.** If the consumer crashes, it re-reads from
  its last offset, so handlers must tolerate seeing a change twice.
- **Acknowledge the last row polled, even when you filtered it out.**
  Otherwise you poll the same skipped rows again.
- **Don't read the change log by `id` yourself.** `poll_changes` holds back
  rows from transactions that might still commit with lower ids. A
  hand-written `where id > :last` will occasionally skip one.
- **Block on `LISTEN catalog_changes`** instead of polling on a timer.

The OpenFGA sync, the scorecard evaluator and the search indexer are all
consumers built this way. So would be a cost-allocation export, a CMDB
feed, or a Kafka relay.

### Give an agent context

*An assistant answering "is it safe to restart checkout-service?" needs the
service, its dependencies, owners and on-call, in one bounded call, and
only what the asking user may see.*

```sql
set catalog.viewer = 'user:alice';
select jsonb_pretty(api.context(array['component:checkout-service'], p_depth => 1, p_max_resources => 20));
```

The result has `resources` (with owners, properties and per-source
freshness), the `links` between them, and a `truncated` flag. Map it
straight onto an MCP tool. The agent acts as the user, so it can never
leak what the user couldn't open themselves. Carol gets four resources
where Alice gets eight, and nothing in Carol's answer hints at the rest.

Pass `freshness` through to the agent. "GitHub last saw this 3 days ago" is
the difference between a confident answer and a caveated one.

---

## Which entry point answers which question

| Question | As a user (API role) | As the platform (owner) |
|---|---|---|
| What is this, and who owns it? | `api.get`, `api.who_owns` | `catalog.resource` |
| Find things by name | `api.search` | |
| What is around this? | `api.link`, `api.context` | `catalog.link` |
| What changed? | `api.change`, `api.changes_since` | `catalog.change_log` |
| Change a fact or an owner | `api.update` | `catalog.ingest` as a source |
| Who can do what here? | | `authz.access_matrix`, `authz.user_team`, `authz.access_grant` |
| Where did this value come from? | `provenance` and `freshness` columns on `api.resource` | `catalog.resource_source` |
| Is ingestion healthy? | | `catalog.ingestion_run`, `catalog.source` |
| Follow every change | | `catalog.poll_changes`, `catalog.ack_changes` |
| Add a kind or a source | | `catalog.define_kind`, `catalog.define_source` (from git) |

Services other than the catalog don't query the database at all. They ask
OpenFGA, which holds the same model and the same ownership, projected from
`authz.fga_tuples`.
