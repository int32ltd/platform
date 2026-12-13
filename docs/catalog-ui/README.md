# Catalog UI

A browser app for exploring the service catalog: find a resource, see who
owns it and why, and follow its relationships. It is written in Rust and
compiled to WebAssembly, and it signs people in through the catalog server.
It works across several organisations, where an organisation can have child
organisations.

It builds on the [service catalog](../service-catalog/README.md) design, in
particular its [organisations](../service-catalog/reference.md#organisations)
model, and on the API implemented in
[int32ltd/catalog](https://github.com/int32ltd/catalog).

Status: designed, not built.

| Quadrant | Question it answers | Document |
|---|---|---|
| Reference | "What are the screens, routes, endpoints, session rules, build?" | [reference.md](./reference.md) |
| Explanation | "Why WebAssembly, why our own UI layer, why the server signs people in?" | [explanation.md](./explanation.md) |
