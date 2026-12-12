# Explanation

Why the platform is layered this way, and what it costs.

## The problem being solved

A platform that exposes vendor APIs directly to developers (Datadog SDK calls
in app code, Jenkinsfiles checked into every repo, Terraform that names
`aws_instance` in golden-path templates) accumulates two kinds of lock-in:

1. **Vendor lock-in** — swapping Datadog for Dynatrace means touching every
   service that called Datadog directly.
2. **Ownership lock-in** — moving a service from Team A to Team B means
   manually re-granting access in GitHub, AWS IAM, Datadog, Okta, and
   whatever else that service touches, with no single place that confirms
   it's actually done.

Both are the same underlying mistake: something that should be platform
policy (which vendor, who owns what) got hard-coded into developer-facing
surfaces (app code, templates, IAM consoles).

## Why three layers, specifically

**Contract vs. provider adapter** is the standard "stable interface, swappable
implementation" split — the same idea as a CSI driver in Kubernetes, a
Terraform provider, or a Crossplane Composition. The contract is deliberately
*thin*: just enough verbs for every current and plausible provider to
implement. A thin contract is what makes a genuinely new adapter possible
later; a contract shaped around today's incumbent vendor's quirks (e.g.
exposing Datadog-specific tag syntax) just relocates the lock-in one layer
down instead of removing it.

**Binding policy as its own layer**, separate from the contract, is what lets
vendor choice vary *per tenant/environment/region* without that variability
leaking into developer-facing templates. It's also the one file platform
engineers are allowed to put a vendor name in — concentrating that knowledge
in one git-reviewable place is what makes "we're migrating off Datadog" a
single, auditable change instead of a grep-and-replace across every service.

**Ownership as a graph, not as IAM state**, is the part that specifically
answers "can ownership move between entities." If ownership *is* a GitHub
team membership and an AWS IAM group and a Datadog role, moving it is N
manual operations with no transactional guarantee and no single audit event.
If ownership is one edge in a graph (`Component --owned-by--> Team`) and every
vendor's native IAM is a *projection* of that graph, moving ownership is one
graph mutation, and "did it actually move everywhere" is one reconciliation
check instead of N consoles.

This is the same principle Backstage's software catalog and Kubernetes'
controller/reconciliation model both rely on: a declared desired state, and
controllers that continuously push reality toward it. Treating vendor IAM as
generated-and-reconciled (rather than hand-edited) is what keeps it from
drifting out of sync with the graph.

## Trade-offs — what this costs

- **Latency to support a new vendor feature.** If a vendor ships a feature
  the contract doesn't expose a verb for, developers can't use it until the
  contract is extended and an adapter implements it. This is deliberate: the
  alternative is vendor-specific escape hatches that quietly recreate
  lock-in. Where teams genuinely need bleeding-edge vendor-specific features
  faster than the contract can evolve, that's a signal to widen the contract,
  not to bypass it.
- **Upfront cost before any abstraction pays off.** Writing a contract, one
  adapter, and the binding/ownership plumbing for a capability that only ever
  has one provider is pure overhead. Abstract the capabilities where
  multi-vendor reality already exists or is clearly coming (observability,
  CI, cloud), not everything in the capability map on day one — see the
  rollout note in the original design discussion.
- **The graph becomes a single point of failure/trust.** If the ownership
  graph or policy engine is wrong or down, every provider's access reflects
  that. This is the correct trade for having one coherent audit trail instead
  of N inconsistent ones, but it means the graph/policy engine itself needs
  the reliability and review rigor of anything else access-control-critical.

## Relationship to existing OSS patterns

| Pattern used here | Comparable OSS building block |
|---|---|
| Capability contract + provider adapter | Crossplane Composition/Claim, Terraform provider interface, Kubernetes CSI/CNI |
| Flexible entity/relationship graph (the actual ownership-graph store) | PostgreSQL (`jsonb` + recursive queries); DataHub and Backstage's catalog were considered, see below |
| Policy engine over a graph | Open Policy Agent, Cedar, OpenFGA |
| Vendor-neutral telemetry wire format | OpenTelemetry |
| Vendor-neutral ingress/routing contract | Kubernetes Gateway API |
| Sync controller reconciling generated state | Kubernetes operator/controller pattern, External Secrets Operator |

None of this requires inventing new tooling from scratch — it requires
deciding, deliberately, which file is allowed to name a vendor, and making
sure ownership lives in exactly one place.

## Why a Postgres catalog, not Backstage or DataHub

Layer 3's store went through three positions: Backstage, then DataHub, then
the current one, a **Postgres-backed catalog service** with OpenFGA beside it
for access decisions. Its detailed design is in
[`../service-catalog/`](../service-catalog/README.md), and its schema in
[`../data-store/`](../data-store/README.md).

### Why not Backstage

An intermediate version of this design put the ownership/relationship graph
*and* the portal on Backstage, on the strength of its 1.50 catalog
**model-layer system**, which lets plugins declare custom entity kinds with
JSON Schema validation. That was reverted for two reasons, one about the
feature itself and one about what this platform's primary interface
actually is.

**The feature isn't ready to be a source of truth.** The model-layer system
is alpha, opt-in, and explicitly flagged by the Backstage team as subject to
breaking changes. Worse than "unstable" — there's an open, acknowledged bug
(backstage/backstage#36470) where adding a catalog model source swaps out
the built-in entity processor and **relations between built-in kinds and
custom kinds stop being emitted**. That's not cosmetic: it directly
threatens `Component --owned-by--> Team` the moment `Component` becomes a
custom-schema'd kind and `Team` stays built-in — exactly the relation this
whole design depends on. Putting the actual ownership graph on top of that
is the wrong trade regardless of anything else.

**Backstage's main value doesn't apply here.** Backstage's reason to exist
is the portal UI — search, entity pages, scaffolding, a human-facing
catalog. This platform's primary interface is the CLI/API/MCP surface, not
a human portal. Adopting Backstage would mean taking on its alpha catalog
internals (see above) without even using the one thing it's actually good
at and stable on. There's no version of "use Backstage" that makes sense
once the portal isn't the primary interface — so Layer 1 doesn't include it
at all; a human-facing UI, if one is wanted later, is an optional,
independently-addable thing, not a dependency of the architecture.

### Why not DataHub

DataHub replaced Backstage in the next version of this design, for its
stable aspect model, Kafka change-log stream and Timeline API. Working out
the catalog in detail showed two things it does not fit
([full reasoning](../service-catalog/explanation.md#why-postgres-and-not-datahub)):

1. **Kinds must be data.** A new kind of resource (GCS buckets, feature
   flags) should be a reviewed document, not a release. DataHub's entity
   types and relationship names are compiled in (PDL schemas, the entity
   registry) and need a redeploy.
2. **Access must have one opinion.** Access here is derived from ownership
   and identity-provider groups. DataHub brings its own policy engine and
   ownership aspect, which would have to be bypassed or kept in sync with
   that model: two authorization opinions over the same data.

What DataHub provided is reproduced in the catalog database:

- **Aspect model → one generic resource table.** Every kind's properties
  are `jsonb` validated against the kind's JSON Schema; kinds and link types
  are rows, so adding one is a config change.
- **Kafka change stream → the change log as an outbox.** Every write appends
  to `catalog.change_log` in the same transaction. Consumers (OpenFGA sync,
  IAM sync controllers, scorecards, search) read it in commit order with
  their own offsets; a `kafka-relay` consumer publishes it to Kafka where
  Kafka is already run.
- **Timeline API → the same log.** Every change carries actor, diff, reason
  and version, and is queryable as history, filtered by what the caller may
  see.

If DataHub is already running for data-catalogue purposes, it becomes an
ingestion *source* (datasets, pipelines), not the store. OpenMetadata, the
earlier runner-up, was rejected for the same reasons, plus its
source-available licence.

### Architecture sketch: Layer 3 on the catalog service

```
CLI / API / MCP servers  (primary interface — no portal UI required)
        │  REST / GraphQL / agent context
        ▼
Catalog service + PostgreSQL  (the ownership/relationship graph)
  ├─ catalog.resource, catalog.link   — every kind and relationship, as rows
  ├─ effective owners, flattened membership — derived in the write transaction
  ├─ api.* views                      — reads filtered to what the caller may see
  └─ catalog.change_log               — audit trail, history, and outbox
        ▲
        │  catalog.ingest (one write path, per-source observations)
        ├─ connectors: identity provider, GitHub, Kubernetes, cloud, CI, HR, on-call
        └─ manual overrides and kinds, from git
        │
        ▼  openfga-sync consumer (the only writer of tuples)
OpenFGA  (relation-based access decisions for every other service)
  — holds a projection of the graph, never its own copy of "what exists";
    the catalog owns "what exists, who owns it", OpenFGA answers
    "who may do what to it" — two evaluators of one model, kept in
    agreement by a drift check in CI
        │
        ▼
Sync controllers → vendor-native IAM (AWS IAM, GitHub Teams, Datadog RBAC, Okta groups)
  — generated projections, reconciled from OpenFGA's decisions, never hand-edited
```

What this buys, concretely: moving ownership becomes one write of the
`owner` link on the system or component. In the same transaction the
catalog recomputes effective owners for everything that inherits from it and
logs the change; OpenFGA and every downstream RBAC/IAM projection reconcile
from that log. One write, one place, with audit history included rather than
hand-built.

What still has to be built, because nothing OSS does it generically:
**self-service actions** (forms/CLI commands that trigger workflows — wire
to Argo Workflows/GitHub Actions rather than invent a runner; OpenFGA's
`can_run_action` already decides who may run them), **scorecards** (CEL or
JQ rules evaluated by a change-log consumer; the catalog stores the
results), and a **kind editor UI** if anyone needs one (kinds are reviewed
documents in git, so it is optional).
