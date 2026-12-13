# Catalog UI explanation

Why the catalog UI is built the way [reference.md](./reference.md) describes.

Contents:

- [A UI after all](#a-ui-after-all)
- [Why WebAssembly](#why-webassembly)
- [Why our own small UI layer](#why-our-own-small-ui-layer)
- [Why the server signs people in](#why-the-server-signs-people-in)
- [Why one origin](#why-one-origin)
- [Why the graph is drawn by hand](#why-the-graph-is-drawn-by-hand)
- [Decisions and open questions](#decisions-and-open-questions)

---

## A UI after all

The [service catalog](../service-catalog/explanation.md#goals-and-non-goals)
treats the API, the CLI and MCP as the primary surface and a portal as
optional. That still holds for doing things. Exploring is different: "what
does this depend on, who owns that, why can I see it" is a question about a
graph, and people answer those faster by looking at one than by reading
JSON. So the first UI is for exploring only. Writes stay in the API until
there is a reason to put them in a browser.

## Why WebAssembly

The catalog is Rust end to end. A Rust UI compiled to WebAssembly:

- **shares types with the API.** The UI uses the same `catalog-proto`
  messages as the server. A changed field is a compile error in the UI, not
  a blank cell found later;
- **needs no JavaScript toolchain.** No npm, no bundler, no lockfile with
  hundreds of packages and their install scripts. The supply chain is the
  Rust one we already audit;
- **is one language for one small team.** The same tests, lints and review
  habits apply.

The arguments against, and why none decides it:

| Against | Weight here |
|---|---|
| Larger download than a small JavaScript app | A few hundred KB compressed, cached after the first visit; fine for an internal tool |
| Slower edit-and-reload loop than JavaScript dev servers | A rebuild of a small crate takes seconds; acceptable for an exploring UI |
| The best graph-drawing libraries are JavaScript | We need one layout and SVG drawing, which is a few hundred lines ([Why the graph is drawn by hand](#why-the-graph-is-drawn-by-hand)) |
| Fewer people know Rust UI code than React | The UI layer is small and ours; the views read like plain DOM code |
| Debugging in the browser is rougher | Panics go to the console with messages; logic outside the DOM is tested natively with `cargo test` |

## Why our own small UI layer

Rust UI frameworks (Leptos, Dioxus, Yew) would save writing the reactive and
DOM plumbing, but each brings 100 or more crates and its own build
conventions. The first UI is small: a header, search, a resource page and a
graph. It needs a few things:

- elements with event handlers;
- a router;
- one way to call the API.

That is about 700 lines on top of `web-sys`
([Code layout](./reference.md#code-layout)). Owning those lines means:

- every dependency the browser runs is one we chose (six crates, two of
  them ours);
- no framework upgrade can break the UI;
- the code is plain enough to read in an afternoon.

The cost is that we own that plumbing's bugs. It is kept deliberately
simple: each view redraws from its data, with no reactive layer, no virtual
DOM, no server-side rendering and no hydration. A reactive layer (signals
and effects) was planned, but the first screens don't need one: what
changes is what the API returns, and redrawing a view from it is enough. **When to revisit:** if the UI grows into
editing forms, many screens or several people working on it at once, a
framework's tested plumbing will pay for its dependencies. The views are
written as functions from data to elements, so they would port.

The UI calls the API through its own gRPC-Web client over `fetch` rather
than `tonic` with a WebAssembly transport. Unary gRPC-Web is a five-byte
frame header and a trailer frame. `tonic` would bring `hyper`, `tower` and
`http` into the browser for that.

## Why the server signs people in

A browser app can do the OIDC flow itself (PKCE) and keep tokens in memory.
Then any script running in the page, through an injected dependency or a
cross-site scripting bug, can read the tokens and use them elsewhere until
they expire. Current guidance for browser apps (the IETF's *OAuth 2.0 for
Browser-Based Applications*) prefers a backend-for-frontend instead: the
server does the flow and keeps the tokens, and the browser only holds an
`HttpOnly` cookie, which scripts can't read and which is only good on this
origin.

Envoy Gateway can do that at the gateway. It was the first choice, but its
OIDC filter only takes its client secret from a Kubernetes Secret, and the
platform keeps credentials in OpenBao only
([catalog deploy notes](https://github.com/int32ltd/catalog/blob/main/docs/decisions.md#secrets-come-from-openbao-not-kubernetes-secrets-or-the-environment)).
The catalog server already reads its secrets from OpenBao, verifies tokens
and talks to the issuer, so it signs people in itself:

- **No token in the page, no Secret in Kubernetes.**
- **The same check for everyone.** A session's access token goes through
  the same verification as a bearer token from the CLI, an agent or a
  feeder. The session is a way of carrying a token, not a second way of
  trusting someone.
- **Independent of the gateway.** Any reverse proxy in front works.

The cost is code in the server: the code flow, session storage and refresh.
Sessions live in the database, so replicas share them and a restart doesn't
sign everyone out. Tokens in the database are encrypted with a key from
OpenBao, and cookies are stored only as hashes. A database dump alone
yields neither tokens nor usable cookies.

## Why one origin

Serving the UI, the API and sign-in from one host keeps the security rules
simple:

- the cookie is `SameSite=Strict` and `__Host-` (no `Domain`, so no other
  subdomain sees it);
- the API answers no CORS preflight at all, which is what makes cookie
  authentication safe against cross-site requests;
- the Content Security Policy can be `'self'` everywhere.

Embedding the files in the server binary keeps it one image and one
deployment, and the UI's version always matches the API it was built
against.

## Why the graph is drawn by hand

A catalog graph around one resource is tens to a few hundred nodes. At that
size a force-directed layout running for a fixed number of steps is fast
enough in WebAssembly and looks reasonable for any shape of graph. Seeding
it from the refs makes the same graph come out the same way each time,
which people need in order to find things again. Drawing is SVG: plain
elements that the browser handles for hit-testing, text and zoom, and that
the table view mirrors for accessibility. A general graph library would add
a JavaScript dependency or a large crate for features we don't need.

## Decisions and open questions

Decided:

- The first UI explores only: search, resource pages, the relationship
  graph, switching organisations.
- Rust compiled to WebAssembly, on our own small UI layer and gRPC-Web
  client. Six crates in the browser, two of them ours.
- The catalog server signs people in (OIDC code flow with PKCE) and keeps
  tokens server-side. The browser gets an `HttpOnly`, `SameSite=Strict`
  session cookie only.
- UI, API and sign-in on one origin. The UI is embedded in the server
  binary behind a feature.
- The graph uses a deterministic force-directed layout drawn as SVG, with a
  table equivalent.

Open:

1. **Branding per organisation.** ZITADEL shows each organisation's own
   login page. Should the UI also take colours and logo from the
   organisation? Recommendation: not in the first version.
2. **Remembering the last organisation.** Recommendation: the URL only.
   Nothing is stored beyond `sessionStorage`'s recent resources.
3. **When to add writes.** The first candidate is manual edits of
   `manual`-source properties. That needs `can_edit` checks surfaced in the
   API and forms, which is where a framework might start paying for itself
   ([Why our own small UI layer](#why-our-own-small-ui-layer)).
