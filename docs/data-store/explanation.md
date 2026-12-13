# Data store explanation

Why the catalog's PostgreSQL schema is shaped the way it is. For the exact
tables, functions and roles, see [reference.md](./reference.md). For the
catalog design this implements, see
[`../service-catalog/explanation.md`](../service-catalog/explanation.md), which
already decided on "a Postgres-backed catalog service rather than DataHub"
and sketched the storage in one paragraph. This document is that paragraph
worked out.

Contents:

- [The model in seven ideas](#the-model-in-seven-ideas)
- [What the store has to do](#what-the-store-has-to-do)
- [One generic resource table, not a table per kind](#one-generic-resource-table-not-a-table-per-kind)
- [Observations and the merge are stored separately](#observations-and-the-merge-are-stored-separately)
- [Links: one row per edge per source](#links-one-row-per-edge-per-source)
- [Two identifiers: `id` inside, `ref` outside](#two-identifiers-id-inside-ref-outside)
- [Ownership is materialised, synchronously](#ownership-is-materialised-synchronously)
- [People and grants are resources and links](#people-and-grants-are-resources-and-links)
- [Membership is flattened, but only as a projection](#membership-is-flattened-but-only-as-a-projection)
- [Visibility lives in one view, not in row-level security](#visibility-lives-in-one-view-not-in-row-level-security)
- [Two evaluators, one model](#two-evaluators-one-model)
- [Roles without a superuser](#roles-without-a-superuser)
- [The viewer is a session setting](#the-viewer-is-a-session-setting)
- [Writes go through functions](#writes-go-through-functions)
- [The change log is the outbox](#the-change-log-is-the-outbox)
- [Deletion is slow on purpose](#deletion-is-slow-on-purpose)
- [What the store does not do](#what-the-store-does-not-do)
- [Decisions and open questions](#decisions-and-open-questions)

---

## The model in seven ideas

The rest of this document is about mechanisms. This section covers the ideas
underneath them, and what each one changes for the people using the
catalog. Each ends with where the mechanism is explained, and a
[how-to](./how-to.md) that puts the idea to work.

### 1. Everything is a resource, every relationship is a link

A service, a queue, a team, a person, an identity group, a kind definition,
a source and the platform itself are all rows in one table. "Depends on",
"runs as part of", "owned by", "is a member of" and "administers" are all
rows in another.

**In practice:** there is one way to ask questions. "What breaks if
cart-service fails?", "what does Payments own?" and "who administers the
platform?" are all walks over the same two tables, with the same filter
and the same history. A new kind of thing (GCS buckets, feature flags, ML
models) is a document in git, not a schema migration or a new service.

**Mechanism:** [one generic resource table](#one-generic-resource-table-not-a-table-per-kind),
[people and grants are resources and links](#people-and-grants-are-resources-and-links).
**How-to:** [find what an outage will take down](./how-to.md#find-what-an-outage-will-take-down),
[add a new kind](./how-to.md#add-a-new-kind-of-resource-and-its-source).

### 2. Facts are kept as sources said them; the catalog's view is derived

The catalog never owns the truth about a repository, a group or a queue.
GitHub, Entra ID and AWS do. It keeps what each source last said,
separately, and derives the view people see from those statements by
explicit rules: one source is authoritative for each property, and a manual
override beats an automated assertion for single-valued links.

**In practice:**
- A wrong value has a clear fix location. The store tells you which source
  owns it, and refuses an edit that the next sync would overwrite.
- Disagreements between sources are a report, not silent data loss.
- Overrides undo cleanly. Remove a manual owner, and the source's value
  applies again, with no record of "what it was before" to keep.
- Removing a source removes exactly what it said.

**Mechanism:** [observations and the merge are stored separately](#observations-and-the-merge-are-stored-separately),
[links: one row per edge per source](#links-one-row-per-edge-per-source).
**How-to:** [correct a wrong fact](./how-to.md#correct-a-wrong-fact),
[find where sources disagree](./how-to.md#find-where-sources-disagree),
[hand a service over temporarily](./how-to.md#hand-a-service-over-temporarily-then-give-it-back).

### 3. Ownership is declared in few places and inherited

Teams declare ownership where they already work: a component's catalog
file names its team, a system names its team. Everything else (workloads,
queues, databases, repositories, action runs) carries a pointer to its
component, as a tag or label, and inherits from it. An explicit owner beats
an inherited one.

**In practice:**
- Tagging a queue with its component is all the ownership work it ever
  needs.
- A transfer or a reorg is one link change, and everything below follows.
- A component that names its own owner stays put when its system moves.
- "Unowned" is a state you can query, so ownership gaps can be measured and
  closed.

**Mechanism:** [ownership is materialised, synchronously](#ownership-is-materialised-synchronously).
**How-to:** [find who to page](./how-to.md#find-who-to-page-for-a-resource),
[move a system to another team](./how-to.md#move-a-system-to-another-team),
[find resources nobody owns](./how-to.md#find-resources-nobody-owns).

### 4. Access is derived, never granted per resource

Who may see or change a resource follows from three facts: what owns it,
which identity groups back that team, and who is in those groups. The
store keeps no access list on any resource. The few grants that are not
about ownership (platform admins, auditors, kind-wide editors) are links
too, and changing them needs the same privilege as transferring ownership.

**In practice:**
- There are no access tickets for catalog resources. Joining a team's group
  in the identity provider is joining the team.
- Offboarding is removal from a group. Access ends when the next sync
  commits.
- An access review is a review of group membership plus one short list of
  grants, because there is nothing else to review.
- Ownership mistakes are also access mistakes, so they get fixed quickly.

**Mechanism:** [membership is flattened, but only as a projection](#membership-is-flattened-but-only-as-a-projection),
[visibility lives in one view](#visibility-lives-in-one-view-not-in-row-level-security),
[two evaluators, one model](#two-evaluators-one-model).
**How-to:** [give someone access, or take it away](./how-to.md#give-someone-access-or-take-it-away),
[review who can access a resource](./how-to.md#review-who-can-access-a-resource-and-why).

### 5. Derived state is computed when facts change, not when they are read

Owners, flattened membership and the merged properties are computed inside
the transaction that changes the facts they depend on, and stored. Reads
only look them up.

**In practice:**
- A filtered read costs about the same as an unfiltered one, so dashboards,
  search and agents can hit the catalog freely instead of the source
  systems.
- There is no window in which a transferred service is still visible to
  its old team.
- The cost lands on rare writes. A large reorg is one bigger transaction,
  not a slower catalog.

**Mechanism:** [ownership is materialised, synchronously](#ownership-is-materialised-synchronously),
[writes go through functions](#writes-go-through-functions).
**How-to:** [list what a team owns, and what it costs](./how-to.md#list-what-a-team-owns-and-what-it-costs).

### 6. Every write is an event, and the log is the integration point

Every change, from a connector, a person or the platform's own
configuration, goes through one write path. That path appends to one log,
recording the actor, the diff, the reason and the effects (an ownership
change caused by a link change is its own entry, in the same transaction).

**In practice:**
- "Who changed this, when and why?" always has an answer, including for
  schema and access changes.
- Anything that should react to the catalog is a consumer of the log, with
  its own offset: the OpenFGA sync, scorecards, search, a Slack
  notification, a CMDB export. None of them polls the tables or needs its
  own copy of the rules.
- Users see the same history, filtered and redacted to what they may see.

**Mechanism:** [the change log is the outbox](#the-change-log-is-the-outbox).
**How-to:** [find who changed something](./how-to.md#find-who-changed-something-and-why),
[react to changes](./how-to.md#react-to-changes).

### 7. Absence is evidence, not proof

A source failing to mention something is weaker evidence than a source
reporting it. A resource disappears only when every source that knew it
has stopped seeing it for a while. A sync that suddenly sees far fewer
resources is held for a human instead of acted on.

**In practice:**
- An expired token or a revoked IAM permission produces an alert, not an
  empty catalog.
- A service GitHub forgot about but PagerDuty still pages for stays
  visible.
- A deletion that was a mistake is undone by the next sync that sees the
  resource, with its history intact.

**Mechanism:** [deletion is slow on purpose](#deletion-is-slow-on-purpose).
**How-to:** [check that sources are fresh and syncs are not held](./how-to.md#check-that-sources-are-fresh-and-syncs-are-not-held).

## What the store has to do

The catalog design asks five things of its store:

1. **Kinds are data.** A new resource type or link is a config change, not a
   deploy, and certainly not a migration.
2. **Many sources, one resource.** HR, the identity provider, PagerDuty and
   git all describe the same team. Each owns some properties, and the store has
   to remember who said what.
3. **Ownership is inferred and access follows it.** The resolver is the only
   place ownership logic lives. OpenFGA and the query filter consume its output.
4. **Cheap, permission-filtered reads.** Agents and dashboards hit the catalog
   instead of the source systems, so every read is filtered and none of them
   fan out.
5. **Everything is auditable and streamable.** Every change is logged with
   actor, diff and reason, and consumers (OpenFGA sync, scorecards, search)
   react to it without polling.

At ~500k resources, ~5M links and ~10k changes per minute at peak, one Postgres
primary does all of this. Each section below covers one choice and what it
costs.

## One generic resource table, not a table per kind

Every resource, of every kind, is a row in `catalog.resource`, with its
properties in a `jsonb` column. Kinds are rows in `catalog.kind` and
`catalog.link_type`.

The alternative is a table per kind (`component`, `aws_rds_instance`, ...)
with typed columns. It gives real column types, `not null`, check constraints
and smaller indexes. It also makes every new kind a `create table` and every
new property an `alter table`, deployed through migrations. That contradicts
requirement 1, and it puts schema changes on a different path from the audited
catalog write that the design wants for them. The service catalog explanation
rejected DataHub for exactly this reason ("entity types are compiled in"), and
a table per kind would bring the same problem back in a different form.

What the generic table costs, and how each cost is paid:

| Cost | Mitigation |
|---|---|
| No column types or constraints on properties | The kind's JSON Schema is validated by the API layer on write. `pg_jsonschema` could move this into the database if a second write path ever appears. |
| One GIN index over every kind's properties | `jsonb_path_ops` handles containment (`@>`) queries well at this size. A hot property on a big kind gets a partial expression index: `create index on catalog.resource ((properties->>'tier')) where kind = 'component'`. That is a data-driven, additive change. |
| Queries are less self-describing | The GraphQL layer generates a typed schema per kind from `catalog.kind`, so typing comes back at the API. |

## Observations and the merge are stored separately

`catalog.resource_source.observed` holds what each source last reported,
whether or not it won. `catalog.resource.properties` is the merge, recomputed by
`catalog.merge_properties` on every write, and `property_provenance` records
the winner of each property.

Storing only the merged value would be smaller, but it loses information the
design needs. The catalog reference says the loser's value is "retained in
provenance but not applied". Without the raw observations, changing a claim
priority, or retracting a source, can only re-merge forward from what happens
to be stored. With them, the merged view can always be rebuilt from first
principles, and a "these two sources disagree" report is a plain query.

Each write is a patch of the writing source's observation (keys given are
replaced, `null` removes a key). The same call therefore works for a full
snapshot from a connector and for a single-field manual edit.

## Links: one row per edge per source

`catalog.link` has a row for every (edge, asserting source). The edge exists
while any source asserts it, which is the catalog's rule that "links are
unioned across sources". Retracting a source removes only that source's rows.

Two columns carry the harder rules:

- **`to_id` is nullable.** A link stores `to_ref` (the target reference) and
  `to_id` (the target row) once it exists. Ingestion order is not
  controllable, so a Kubernetes workload can name `component:fraud-scorer`
  before GitHub has delivered it. The row is stored dangling, contributes no
  owner, and a trigger attaches it when the component appears. The same
  column provides tombstones: a hard delete sets `to_id` back to null
  (`on delete set null`), so a re-created resource reattaches by `to_ref`. For
  kinds marked `materialise_on_reference` (`system`), a dangling link creates
  an `unmatched` placeholder instead, as the catalog design specifies.
- **`applied` resolves single-valued conflicts.** GitHub's catalog file says
  checkout-service is owned by Payments. A platform admin transfers it to
  Search. Both assertions are facts worth keeping. Exactly one is applied: a
  `manual` override wins, otherwise the earliest assertion does. The resolver,
  the membership projection and the API only follow applied rows. Removing the
  override restores the source's value with no extra bookkeeping. This is the
  link equivalent of property claims.

Graph traversals (ownership, dependents, agent context) are recursive CTEs
over this table, using the forward and reverse indexes. The depths involved
are 2 to 6 hops, which Postgres handles comfortably. The catalog reference
already said a graph database is "not justified until traversal patterns prove
otherwise", and nothing here changes that.

## Two identifiers: `id` inside, `ref` outside

Every resource has a `bigint` surrogate `id`, used by foreign keys and joins,
and a generated, unique `ref` (`component:checkout-service`), used by
everything outside the database: the API, OpenFGA tuples, `effective_owners`,
the change log, and links' `to_ref`.

`ref` is stable because the catalog makes `identifier` immutable. A rename in
the source system is a new identifier only if the mapping says so; otherwise
identity resolution matches it by `identity_keys`. `id` never leaves the
database, so internal renumbering (a restore from backup, a future sharding
scheme) cannot break a consumer.

## Ownership is materialised, synchronously

`effective_owners` is a `text[]` of team refs on every resource, with a GIN
index. It is written only by `catalog.recompute_owners`, which calls
`catalog.resolve_owners` (itself a thin layer over `catalog.owner_paths`, the
one implementation of the algorithm). The resolver runs **inside the write
transaction**: when a link that matters to ownership changes, the resource and
everything that inherits through it are recomputed before commit.

Why materialise: the visibility predicate runs on every read, against every
candidate row. `effective_owners && viewer_teams` against a GIN index is cheap.
Resolving ownership on the fly with a recursive walk per row is not.

Why synchronous rather than as a change-log consumer: the window in which
`effective_owners` is stale is a window in which access is wrong. A
transferred service would stay visible to its old team, and a newly tagged
queue would stay invisible to its new one. Doing it in the transaction makes
the window zero, and makes the log show the write and its ownership effect
together (`op = update` followed by `op = owners`).

The cost is write amplification. Changing a system's owner rewrites every
component in it and every workload, queue and database under those
components. At the stated scale that is thousands of rows at worst, in a rare,
privileged write, and fine in one transaction. If a deeper hierarchy ever
makes it slow, the same function moves behind the outbox as a consumer, and
`effective_owners` becomes eventually consistent with a measured lag. That
trade can be made later without changing the schema.

A team owns itself. Without that rule, a team's members would see their own
team's sensitive properties redacted, because a team has no `owner` link.

## People and grants are resources and links

The catalog's founding rule is that permissions are part of the map. So
there is no `users`, `groups`, `teams` or `grants` table. People and access
use the same two tables as everything else:

| Fact | Stored as |
|---|---|
| a person or service principal | resource of kind `user` |
| an identity provider group | resource of kind `identity_group` |
| a team | resource of kind `team` |
| group membership (nested) | `identity_group --members--> user \| identity_group` |
| which groups back a team | `team --backedBy--> identity_group` |
| platform admins and auditors | `platform:default --admins/auditors--> user \| identity_group` |
| kind-wide editors | `kind:<id> --editors--> team \| identity_group` |

That buys the same things for access that every other fact gets. A grant is
ingested from its source (or written through git as `manual`), shows up in
the change log with actor and reason, appears on the group's or team's
neighbourhood in `api.link` and `api.context`, and reaches OpenFGA through the
same tuple projection. "Who can administer the platform?" and "who can edit
RDS instances?" are graph queries, not lookups in a side table.

The `authz` schema holds no facts at all. Its tables are a cache derived from
these links (next section), and its views (`group_user`, `access_grant`,
`fga_tuples`) are read-only lenses over them.

These links are marked **privileged** on their link type. That has two
effects. A change to one rebuilds the access projections in the same
transaction. And changing one through the API needs `can_transfer`, exactly
like changing an owner. Without that rule, a team owns itself, so any member
could put another group behind their team (`backedBy`), and a kind editor of
`kind` could make themselves an editor of every kind.

## Membership is flattened, but only as a projection

The catalog keeps groups nested exactly as the identity provider asserts them,
as `members` links between `identity_group` and `user` resources. The catalog
reference says "flattening happens in the policy engine, not here", and as
far as the facts go, that holds.

The query path still needs "which teams is this user in" on every request.
Walking nested groups per request is exactly the cost the catalog exists to
avoid. So `authz.user_team` (and `user_role`, `user_kind_grant`) are projections,
rebuilt by `authz.refresh_memberships()` in the same transaction as any change
to a privileged link (`members`, `backedBy`, `admins`, `auditors`, `editors`).
They are the database's copy of what OpenFGA computes from the same tuples.
They are never written by hand, and the
[drift check](./reference.md#drift-check) compares them with a fresh rebuild
and the database's decisions with OpenFGA's.

Doing this in-transaction means a removal in the identity provider stops
granting access as soon as the next delta sync commits. That keeps the
membership-freshness SLO a property of the connector's cadence, not of a
second asynchronous hop.

## Visibility lives in one view, not in row-level security

Postgres row-level security is the obvious tool. It was considered and not
used, for three reasons:

1. **The rule is not only about rows.** `org` kinds are listed to everyone
   with sensitive properties redacted. RLS can hide rows; it cannot redact a
   key inside a `jsonb` column. Redaction would need a view anyway, so the
   rule would live in two places: the RLS policy and the view.
2. **Superusers and table owners bypass RLS.** Making it hold for the write
   functions, the owner and maintenance jobs means `force row level security`
   and per-role exceptions. That is more mechanism to get right than the
   problem needs.
3. **Hidden things leak through joins.** Links, history, search hits and
   ownership paths must all respect the same rule. With RLS on every table,
   each policy must re-derive visibility of the rows it references.

Instead, the API role (`<owner>_api`) has no privilege on any `catalog`
table. Everything it can read is an `api.*` view owned by the database owner,
and every view is built on `api.resource`, which holds the only copy of the
predicate:

```sql
where r.deleted_at is null
  and (r.effective_owners && viewer_teams or r.kind = any (readable_kinds))
```

`api.link` joins `api.resource` on both ends, `api.change` joins it and
redacts diffs, and `api.who_owns` masks path steps that fail it. The views are
`security_barrier`, so a caller's own `where` clause cannot run a leaky
function over rows the predicate would have removed. The viewer-derived sets
are computed once per query in a materialised CTE, not once per row.

## Two evaluators, one model

The database's visibility rule and OpenFGA answer the same questions. That
overlap is deliberate, and it is bounded.

**Why both.** The catalog's own reads must be filtered inside the SQL query:
search, lists, graph traversal and agent context all combine the permission
filter with other predicates, joins and paging. Asking OpenFGA per row, or
intersecting a full `ListObjects` result with a filtered page, does not scale.
Everything else on the platform (the platform API checking a capability
request, action runners, gateways) must not query the catalog database at
all. It needs a decision service, and OpenFGA is that service.

**Who is authoritative where.**

| | SQL rule | OpenFGA |
|---|---|---|
| Callers | the catalog API only | every other service |
| Relations | `can_view`, `can_view_sensitive`, `can_edit`, `can_transfer` | all of them, plus `can_run_action` and action `runner` |
| Input | the graph tables and `authz` projections | tuples from `authz.fga_tuples` |

**What keeps it one model:**
- **Ownership is resolved once.** Both evaluators read `effective_owners`, and
  neither walks the inheritance graph.
- **The tuples are a projection of the graph** written only by the catalog. Nobody
  edits OpenFGA by hand.
- **The model lives in one file,** `fga/model.fga`. The docs embed it verbatim,
  and a check fails if the copy differs.
- **A model change is one pull request** that edits that file and the SQL
  rule together.
- **The [drift check](./reference.md#drift-check) proves agreement.** It runs
  every shared relation for every user and resource through both evaluators,
  on the same tuples, in CI.

What the overlap costs is maintenance: the rule is written twice, in two
languages. The drift check turns that cost from a silent risk into a failing
build, and its coverage map flags any relation added to one side only.

Where the two deliberately differ, the drift check says so on every run
instead of hiding it. Today there is one such difference: OpenFGA's `user:*`
admits unknown principals to `org`-visible kinds, while the database shows a
non-user viewer nothing. That is accepted because callers authenticate users
before asking.

## Roles without a superuser

The schema never needs a superuser. The database owner creates and owns every object, and the
four extra roles it separates privileges with (`<owner>_api`, `_ingest`, `_consumer`,
`_auditor`) are provided to it, not created by it: they exist before the schema loads, as
`NOLOGIN` roles the owner may `SET ROLE` to but doesn't inherit.

That is how a shared PostgreSQL works, and how the demo runs on the local environment: an
app's role owns its database but has no `CREATEROLE`, and the environment creates the extra
roles it asks for (`databaseRoles` in `.localenv.yaml`). Naming them after the owner keeps them
from colliding with other apps' roles, because role names are cluster-wide. In production the
same roles are granted to the login roles that need them: the catalog service's login gets
`<owner>_api`, each connector's login gets `<owner>_ingest`.

## The viewer is a session setting

The catalog service connects with a login that holds the API role and, per request, runs
`set local catalog.viewer = 'user:alice'`. Every `api` view reads it.

The alternative, a database role per end user, would mean ~100k roles synced
from the identity provider, plus connection pooling per role. The catalog
explanation already establishes that the catalog API is the single
enforcement point and the only caller of OpenFGA. End users and agents never
get a database connection. The setting carries the identity the API has
already authenticated, the same way it carries it to OpenFGA `Check`.

The trust boundary is therefore the service's credential, not the setting.
Anything holding that credential can act as any user, exactly as anything
holding the API's OpenFGA credential can. A viewer that is not a live `user`
resource (unset, unknown, or offboarded and tombstoned) is nobody, and sees
nothing.

## Writes go through functions

No role but the owner can `insert` into a `catalog` table. Sources call
`catalog.ingest` and `catalog.retract`. Users write through `api.update`,
which checks `can_edit`, and `can_transfer` for ownership and access-granting
changes, then calls
`catalog.ingest` as the `manual` source with the user as actor. Platform
configuration arrives through `catalog.define_kind` and
`catalog.define_source`, from the git reconciler.

That is what makes the derived state trustworthy. Merging, link validation,
single-valued precedence, placeholder creation, ownership recompute,
membership refresh and the change log all happen in one transaction, on one
code path, whatever the writer. The few rules that must hold even against a
future second path are triggers: link validation, dangling attachment, and an
append-only change log.

A kind and a source are each also a resource (`kind:component`,
`source:aws-prod-4711`), written by `manual` as actor `git`. Schema and mapping
changes therefore appear in the same change log, with the same diff format, as
any other fact.

## The change log is the outbox

`catalog.change_log` is append-only, partitioned by month, and is at once:

- the **audit trail**: actor, diff, reason, version, per change;
- the **outbox**: consumers poll it through `catalog.poll_changes`, with
  offsets in `catalog.consumer`;
- the **history** users see through `api.change`, filtered and redacted.

This settles the catalog's open question 4 (Kafka or outbox) in favour of
not needing to decide now. The outbox is enough at the stated scale. If Kafka
is already run, a `kafka-relay` consumer publishes the log to the
`catalog.changes` topic, and nothing else changes.

The subtle part is reading an outbox by sequence number. Ids are assigned when
a row is inserted, not when its transaction commits. A consumer that reads
"everything after id 100" can miss id 99 if that transaction commits a moment
later. So each row records its `tx_id` (`pg_current_xact_id()`), consumers read
in `(tx_id, id)` order, and they read only rows with `tx_id` below the oldest
transaction still running (`pg_snapshot_xmin(pg_current_snapshot())`). Below
that line no new row can ever appear, so an offset never skips one. A
`pg_notify` on every insert lets consumers block on `LISTEN` instead of
polling on a timer.

Monthly partitions keep the active partition small and make retention a
`drop table`. Rows are never updated, so there is no bloat to vacuum.

## Deletion is slow on purpose

Nothing disappears in one step:

1. A source **retracts** a resource (an event-driven delete) or, for full-sync
   sources, a completed full run marks every resource it did not see as
   **stale**.
2. Only when **every** source considers a resource stale for longer than the
   kind's `stale_after` does the **sweep** tombstone it. A resource that
   GitHub stopped reporting but PagerDuty still pages on stays.
3. A tombstone is hidden from the API, keeps its history and links, and is
   **restored** by any source that sees it again. Hard deletion is a separate
   retention job.

A full run that sees far fewer resources than the last completed one (more
than 20% fewer, by default) is **held**: nothing is marked stale until a human
releases it. A revoked IAM permission or an expired token looks, to a naive
full sync, exactly like everything having been deleted. This guard turns
that into a held run and an alert instead of an empty catalog.

## What the store does not do

- **Evaluate expressions.** Mappings run in connectors; scorecard rules run in
  the scorecard consumer. The store holds their definitions (as resources) and
  their results (`scorecard_result`, `scorecard_history`). Whether the
  language is CEL or JQ (catalog open question 3) does not affect the schema.
- **Validate JSON Schema.** The API does, on write. See the table in
  [One generic resource table](#one-generic-resource-table-not-a-table-per-kind).
- **Talk to OpenFGA.** `authz.fga_tuples` says what the tuple set should be;
  the `openfga-sync` consumer writes the difference.
- **Execute actions.** An `action_run` is a resource, written through the
  ingestion API by the runner as a source, and it inherits ownership from its
  target.

## Decisions and open questions

Decided here:

- One `catalog.resource` table with `jsonb` properties for every kind; kinds
  and link types as rows.
- Per-source observations stored, merged view derived, provenance per property.
- Links stored per asserting source; dangling links kept and attached by
  trigger; single-valued conflicts resolved by `manual` first, then earliest.
- `effective_owners` and flattened membership materialised synchronously,
  inside the write transaction.
- Users, groups, teams and the platform are resources; membership and grants
  (admins, auditors, kind editors) are privileged links. `authz` holds only
  derived data.
- Visibility as one `security_barrier` view over tables the service role
  cannot read, not row-level security; viewer passed as a session setting.
- All writes through `security definer` functions; integrity rules that must
  survive a second write path as triggers.
- The change log doubles as the outbox, read by `(tx_id, id)` behind the
  snapshot horizon; Kafka is an optional relay.
- Two evaluators of one model: the SQL rule for the catalog's own queries,
  OpenFGA for every other service; a drift check in CI proves they agree.

Open, needing a decision:

1. **Source authentication at the database.** Today any role granted
   the ingest role may name any source. Binding each connector's login role to
   its source (a `db_role` column on `catalog.source`, checked against
   `session_user` in `catalog.ingest`) closes that gap. Recommended before more
   than one team operates connectors.
2. **Single-valued precedence beyond `manual`.** "Earliest assertion wins"
   is deterministic but arbitrary when two automated sources disagree (for
   example, CODEOWNERS and a portfolio tool both naming a component owner).
   Options: a per-kind link priority mirroring `property_claim.priority`, or
   treating the disagreement as a report and keeping earliest-wins.
   Recommendation: start with the report, and add priority only if a real
   conflict needs it.
3. **Incremental membership refresh.** `authz.refresh_memberships()` rebuilds
   the projections in full. That is fine for the demo and for thousands of
   users, but at 100k users with frequent delta syncs it should recompute only
   the teams reachable from the changed group. The full rebuild also makes
   concurrent privileged-link changes take turns: it holds an advisory lock so
   two rebuilds can't insert the same rows (catalog migration `0006`).
4. **Synchronous ownership recompute limits.** As above: measure the largest
   subtree under a system. Move recompute behind the outbox only if a
   real transfer exceeds an agreed transaction budget.
5. **Users and groups have no owner.** `user` and `identity_group` resolve to
   unowned, which is correct (the identity provider owns them, and they are
   `org`-visible), but ownership-coverage reports must exclude them rather than
   count them as debt.
