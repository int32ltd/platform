# Documentation

Each topic is written as a [Diátaxis](https://diataxis.fr) doc set, so every
document answers one kind of question:

| | Tutorial<br>*learn by doing* | How-to guides<br>*do a task* | Reference<br>*look it up* | Explanation<br>*understand why* |
|---|---|---|---|---|
| [**Platform abstraction**](./platform-abstraction/) | [tutorial.md](./platform-abstraction/tutorial.md) | [how-to-guides.md](./platform-abstraction/how-to-guides.md) | [reference.md](./platform-abstraction/reference.md) | [explanation.md](./platform-abstraction/explanation.md) |
| [**Service catalog**](./service-catalog/) | the [ownership demo](../demos/service-catalog-ownership/) | — | [reference.md](./service-catalog/reference.md) | [explanation.md](./service-catalog/explanation.md) |
| [**Data store**](./data-store/) | [tutorial.md](./data-store/tutorial.md) | [how-to.md](./data-store/how-to.md) | [reference.md](./data-store/reference.md) | [explanation.md](./data-store/explanation.md) |
| [**Catalog UI**](./catalog-ui/) | — | — | [reference.md](./catalog-ui/reference.md) | [explanation.md](./catalog-ui/explanation.md) |

**Platform abstraction** is the overall design: how every capability is
exposed through a vendor-neutral contract, with a binding policy choosing the
vendor and an ownership graph deciding access.

**Service catalog** is the detailed design of that ownership graph (Layer 3):
kinds, resources and links, access derived from identity groups, ingestion,
and the query surface for agents.

**Data store** is the PostgreSQL database behind the service catalog: tables,
derivations, the permission-filtered read surface and the change log.

**Catalog UI** is the browser app for exploring the catalog: Rust compiled to
WebAssembly, signed in through the catalog server, across organisations
with a parent–child hierarchy.

Runnable demos live in [`../demos/`](../demos/), not here. Docs link to them.
The catalog service's code (API server, client, feeder SDK) is in
[int32ltd/catalog](https://github.com/int32ltd/catalog), which builds on the
service catalog and data store designs.

## Conventions

- One folder per topic, containing `README.md` plus one file per Diátaxis
  quadrant the topic has. Leave out a quadrant rather than writing a
  placeholder.
- Diagrams go in the topic's `diagrams/` folder as `*.drawio.png`, exported
  from draw.io with the source embedded, so the PNG is the editable file.
  Name them in kebab-case.
