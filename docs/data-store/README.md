# Data store

The PostgreSQL database behind the [service catalog](../service-catalog/):
kinds, resources, links and per-source provenance; ownership and flattened
membership derived inside the write transaction; one permission-filtered read
surface; and a change log that doubles as the audit trail and the outbox.

This is the detailed design of the "Postgres-backed catalog service" chosen in
[`../service-catalog/explanation.md`](../service-catalog/explanation.md#why-postgres-and-not-datahub).

| Quadrant | Question it answers | Document |
|---|---|---|
| Tutorial | "Show me it working." | [tutorial.md](./tutorial.md) |
| How-to | "How do I page the owner, review access, add a kind, react to changes?" | [how-to.md](./how-to.md) |
| Reference | "What exactly are the tables, functions, views and roles?" | [reference.md](./reference.md) |
| Explanation | "Why is it built this way?" Starts with [the model in seven ideas](./explanation.md#the-model-in-seven-ideas). | [explanation.md](./explanation.md) |

## What it is for

The store answers questions that otherwise mean asking several systems and
several people. Each of these is a single query, filtered to what the person
asking may see:

| Who | Question | How-to |
|---|---|---|
| On-call engineer | Who owns this alerting queue, and how do I reach them? | [find who to page](./how-to.md#find-who-to-page-for-a-resource) |
| Incident commander | What else goes down with this service, and whose is it? | [find what an outage will take down](./how-to.md#find-what-an-outage-will-take-down) |
| Team lead, FinOps | What does my team own, and what does it cost? | [list what a team owns](./how-to.md#list-what-a-team-owns-and-what-it-costs) |
| Engineering manager | Search takes over Commerce: what moves, and who gains access? | [move a system](./how-to.md#move-a-system-to-another-team) |
| Security, audit | Who can read the production database, and through which group? | [review access](./how-to.md#review-who-can-access-a-resource-and-why) |
| Platform team | What is unowned, where do sources disagree, is any sync broken? | [keeping the map healthy](./how-to.md#find-resources-nobody-owns) |
| Platform engineer | We now run GCS buckets: how do they get owners and access? | [add a new kind](./how-to.md#add-a-new-kind-of-resource-and-its-source) |
| Integration builder, agent builder | Tell me when ownership changes; give my assistant safe context. | [react to changes](./how-to.md#react-to-changes), [give an agent context](./how-to.md#give-an-agent-context) |

None of these need an access list to maintain, because access is derived
from ownership and identity-provider groups. Nor do they need a sync job per
consumer, because every change goes through one logged write path.

The runnable version is [`demos/data-store/`](../../demos/data-store/): the full
schema plus the ownership demo's worked graph, in a throwaway Postgres 18 pod
in its own `catalog-data-store` namespace. `./demo.sh up && ./demo.sh walkthrough` runs the whole tour.

For a visual guide, open the
[schema page](../../demos/data-store/index.html) and its companion,
[How it works](../../demos/data-store/flows.html) (worked scenarios: define a
kind, create an instance, apply permissions, move ownership), in a browser
(on the local environment, `./demo.sh pages` serves them at
https://catalog-data-store.dev.test/data-store/). The schema page shows every table, view and function, what writes each one,
and the logic behind it. Both must be kept current with the schema (see
[CONTRIBUTING](../../CONTRIBUTING.md#keep-the-data-store-schema-page-current)),
and `./demo.sh test` fails while it is out of date.

## At a glance

```
                    sources (entra-id, hris, github, kubernetes, aws, …)
                                         │
                       catalog.ingest / retract / runs
                                         ▼
 ┌─ catalog ───────────────────────────────────────────────────────────────┐
 │  kind ── link_type        source ── property_claim      ingestion_run   │
 │                                                                         │
 │  resource ◄── resource_source (observed, per source)                    │
 │    │  properties (merged)  property_provenance  effective_owners        │
 │    └── link (per edge, per source; to_id null = dangling)               │
 │                                                                         │
 │  change_log (append-only, monthly partitions, outbox) ──► consumers     │
 └─────────────────────────────────────────────────────────────────────────┘
          │ resolver + membership projection (same transaction)
          ▼
 ┌─ authz ─────────────────────┐     ┌─ api (the API role reads only this) ┐
 │ user_team  user_role        │────►│ resource  link  change  kind        │
 │ access_grant (from links)   │     │ get  search  who_owns  context      │
 │ fga_tuples (→ OpenFGA sync) │     │ changes_since  update               │
 └─────────────────────────────┘     └─────────────────────────────────────┘
```
