# Catalog UI reference

The screens, routes, sign-in and session rules, API use, code layout and
build of the catalog UI. No rationale here; see
[explanation.md](./explanation.md).

Contents:

- [Scope](#scope)
- [Hosting](#hosting)
- [Sign-in and sessions](#sign-in-and-sessions)
- [Organisations in the UI](#organisations-in-the-ui)
- [Routes and screens](#routes-and-screens)
- [Relationship graph](#relationship-graph)
- [API use](#api-use)
- [Code layout](#code-layout)
- [Dependencies](#dependencies)
- [Build and delivery](#build-and-delivery)
- [Accessibility and limits](#accessibility-and-limits)

---

## Scope

The first version is for exploring. It does not change anything.

| In | Out (later) |
|---|---|
| search resources, by text and kind | editing resources or links |
| a resource page: properties, owners and why, provenance, freshness, links | the kind editor |
| a relationship graph around one or more resources, expanded by clicking | self-service actions |
| switching between the organisations the viewer may read; searching one organisation or its whole subtree | scorecards and reports |
| who am I, sign out | administration of organisations and sources |

## Hosting

The catalog server serves the UI, the API and sign-in from one origin, for
example `https://catalog.dev.test`:

| Path | What | Who handles it |
|---|---|---|
| `/`, `/o/…`, `/assets/…` | the UI's files; every UI route returns `index.html` | catalog server, files embedded in the binary at build time |
| `/catalog.v1.CatalogService/*` | the read API, gRPC-Web | catalog server, as today |
| `/auth/login`, `/auth/callback`, `/auth/logout`, `/auth/session` | sign-in and the session | catalog server ([Sign-in and sessions](#sign-in-and-sessions)) |
| `/catalog.v1.IngestService/*` | ingestion | catalog server; bearer tokens only, never a session cookie |

One origin means the session cookie needs no cross-site rules and the API
needs no CORS. The UI is embedded behind a Cargo feature (`ui`) of
`catalog-server`, so a server built without it serves only the API.

Response headers on UI files:

```
Content-Security-Policy: default-src 'self'; script-src 'self' 'wasm-unsafe-eval';
  style-src 'self'; img-src 'self' data:; connect-src 'self'; frame-ancestors 'none';
  base-uri 'none'
Cache-Control: no-cache                    # index.html
Cache-Control: public, max-age=31536000, immutable    # /assets/*, content-hashed names
X-Content-Type-Options: nosniff
Referrer-Policy: same-origin
```

No `form-action`: browsers apply it to the redirect that follows a form
too, and signing out is a form whose answer redirects to ZITADEL.

`'wasm-unsafe-eval'` is the narrow permission browsers need to compile
WebAssembly. No inline script and no third-party origin is allowed.

## Sign-in and sessions

The catalog server signs people in for the UI. It acts as a
backend-for-frontend: the browser never holds an access or refresh token.

### Flow

1. The UI calls `GET /auth/session`. With no valid session it gets `401` and
   sends the browser to `/auth/login?return=<path>`. Add `&org=<org id>` to
   sign in to a particular organisation.
2. `/auth/login` starts the OIDC authorization code flow with PKCE
   (`S256`). It stores `state`, the PKCE verifier, the nonce and `return` in
   a short-lived login record (10 minutes, single use), then redirects to the
   issuer.
3. `/auth/callback` checks `state`, exchanges the code with the client secret
   and the verifier, and validates the ID token (signature, issuer,
   audience, nonce, expiry). It creates a session and sets the cookie, then
   redirects to `return`, which must be a path on this origin.
4. A gRPC-Web request carrying the session cookie is authenticated with the
   session's access token. The token goes through exactly the same
   verification as a bearer token from any other client. When the access
   token is within 60 seconds of expiry, the server refreshes it first.
5. `/auth/logout` (POST) deletes the session, clears the cookie and
   redirects to the issuer's end-session endpoint.

### OIDC client

| Setting | Value |
|---|---|
| ZITADEL application type | web, confidential (`OIDC_APP_TYPE_WEB`, auth method basic) |
| Grant types | authorization code, refresh token |
| Redirect URI | `https://<host>/auth/callback` |
| Post-logout redirect | `https://<host>/` |
| Access token type | JWT |
| Scopes | `openid profile email offline_access urn:zitadel:iam:user:resourceowner urn:zitadel:iam:org:project:id:<catalog project>:aud`; with `org`, also `urn:zitadel:iam:org:id:<zitadel org id>` |
| Client | its own ZITADEL application `catalog-ui` in the catalog's project, separate from the API's client |
| Client id and secret | OpenBao `catalog/ui-oidc` (`client_id`, `client_secret`), read at start-up like the other server secrets |

The `urn:zitadel:iam:org:id:<id>` scope makes ZITADEL show that
organisation's login page and accept only its users.

### Session

| Item | Rule |
|---|---|
| Cookie | `__Host-catalog-session`: 256 random bits, `Secure; HttpOnly; SameSite=Strict; Path=/`, no `Domain` |
| Storage | table `session.session` in the catalog database, keyed by SHA-256 of the cookie value, so a database read doesn't yield usable cookies |
| Contents | subject, home organisation, access token, refresh token, ID token (for logout), expiries, created, last used, user agent |
| Token encryption | AES-256-GCM with a key from OpenBao `catalog/server` key `session_key`; the row id is the associated data |
| Idle timeout | 8 hours since last use |
| Absolute lifetime | 7 days, or the refresh token's lifetime if shorter |
| Replicas | any replica serves any session (database-backed); refresh takes a row lock, so two replicas don't refresh one session at once |
| Cleanup | expired sessions and login records are deleted hourly |
| Revocation | a refresh that ZITADEL refuses ends the session; signing out in ZITADEL ends it at the next refresh |

### Cross-site request protection

- `SameSite=Strict`: browsers don't send the cookie on requests started by
  other sites.
- The API accepts the cookie only on gRPC-Web requests
  (`content-type: application/grpc-web+proto`) whose `Origin` header equals
  the server's own origin. A cross-site page can't send that content type
  without a CORS preflight, and the server answers no preflight.
- `/auth/logout` is a POST from the UI with the same `Origin` check.

### `GET /auth/session`

```json
{
  "subject": "400734732050759706",
  "name": "Local Dev Admin",
  "user": "user:400734732050759706",
  "home": "acme",
  "organisations": [
    {"id": "acme",    "title": "ACME Group", "parent": null,   "depth": 0},
    {"id": "acme-eu", "title": "ACME EU",    "parent": "acme", "depth": 1},
    {"id": "acme-us", "title": "ACME US",    "parent": "acme", "depth": 1}
  ],
  "expiresAt": "2026-12-14T01:13:53Z"
}
```

`organisations` is the viewer's readable set: the home organisation and its
descendants, in tree order. No token appears in this response.

## Organisations in the UI

- An organisation switcher in the header lists the readable set as a tree.
  The current organisation is part of the URL (`/o/{org}/…`), so links can
  be shared.
- Every API call names its organisation in the `x-catalog-organisation`
  header. An organisation outside the readable set gets `NOT_FOUND`, the
  same answer as one that doesn't exist.
- Search has a scope toggle: *this organisation*, or *this organisation and
  its children* (`scope: SUBTREE`). Results then show the organisation of
  each resource.
- Refs are unique within an organisation. Where the UI shows resources from
  more than one organisation, it shows them as `acme-eu / component:checkout`.
- A parent's member browsing a child sees what the child's
  [visibility rules](../service-catalog/reference.md#organisations) allow.
  The UI never hides or adds anything itself; redacted properties appear as
  *hidden*.

## Routes and screens

| Route | Screen |
|---|---|
| `/` | redirect to `/o/{home}/` |
| `/o/{org}/` | search, with recent resources (kept in `sessionStorage`) |
| `/o/{org}/search?q=…&kind=…&scope=subtree` | search results |
| `/o/{org}/r/{kind}/{identifier}` | resource page |
| `/o/{org}/graph?focus={ref},{ref}&depth=2` | relationship graph |
| `/auth/…` | not UI routes; served by the server |

The router uses the History API; the server returns `index.html` for every
`/o/…` path.

**Search.** A query box (the API's web-search syntax: words, `"phrases"`,
`-excluded`, `or`), a kind filter and the scope toggle. Each result shows ref,
title, kind, owners and freshness. Results come in pages of 20.

**Resource page.**

- Header: title, ref, kind, organisation.
- Properties: as a table; each value shows its source (provenance) on
  hover. Redacted properties show as *hidden*.
- Owners: from `WhoOwns`, with every path drawn as a chain, for example
  `prod-checkout-db → checkout-service → payments`.
- Freshness: per source, with the time last seen.
- Links: out and in, grouped by link name; each one links to its resource
  page.
- *Open in graph*, which opens the graph with this resource as the focus.

**Graph.** See [Relationship graph](#relationship-graph).

**Header.** Organisation switcher, search box, the viewer's name, and *Sign
out*.

## Relationship graph

| Item | Rule |
|---|---|
| Data | `GetContext(focus, depth, max_resources = 150)` for the current organisation |
| Expanding | clicking a node runs `GetContext([node], 1)` and merges the result; nodes already shown keep their position |
| Truncation | when the response says `truncated`, a banner offers *show more* (raises `max_resources`, up to 500) |
| Filters | hide link names (for example `members`); hide kinds |
| Ownership | a toggle highlights the paths from the focus to its owners |
| Layout | force-directed (Fruchterman–Reingold), seeded from the refs so the same graph lays out the same way; runs for a fixed number of steps in the browser, then stops |
| Drawing | SVG: one `<g>` per node (kind badge and title), one `<path>` per link labelled with the link name; pan and zoom with pointer and wheel |
| Size | above 300 nodes the layout uses a grid-based approximation for repulsion, so each step stays near-linear |
| Text equivalent | a *table* view of the same data (from, link, to) next to the graph, for keyboard and screen-reader users |

## API use

The UI calls the existing read API over gRPC-Web, unary only:

| Screen | Call |
|---|---|
| search | `SearchResources` |
| resource page | `GetResource`, `WhoOwns`, `GetContext(focus, depth 1)` for links in and out |
| graph | `GetContext` |
| kind filter | `ListKinds` (new) |

API changes the UI needs, all part of the
[organisations](../service-catalog/reference.md#organisations) work except
the last:

| Change | Why |
|---|---|
| `x-catalog-organisation` request header; `organisation` on `Resource` | which organisation a call is about, and where each result lives |
| `SearchResourcesRequest.scope` (`ORGANISATION`, `SUBTREE`) and a page token | subtree search; pages |
| `ListKinds` | the kind filter, kind titles and icons |
| cookie sessions in the server's authenticator | [Sign-in and sessions](#sign-in-and-sessions) |

gRPC-Web framing, done by the UI's own client: a request body is one data
frame (`0x00`, 4-byte big-endian length, protobuf message), sent as
`POST /catalog.v1.CatalogService/<Method>` with
`content-type: application/grpc-web+proto` and `x-grpc-web: 1`. A response
is data frames, then one trailer frame (`0x80`) holding `grpc-status` and
`grpc-message`. Status `16` (`UNAUTHENTICATED`) sends the browser to
sign-in.

## Code layout

A new crate in the catalog repository, `crates/catalog-ui` (`cdylib`), with
the static files in `crates/catalog-ui/static/`:

| Module | What | Size (estimate) |
|---|---|---|
| `dom` | element builder over `web-sys`: `el("div").class("x").child(…).on("click", …)`; handlers are freed with their elements (`wasm-bindgen --weak-refs`) | 150 lines |
| `router` | History API routes ↔ `Route` enum | 250 lines |
| `grpc_web` | unary call over `fetch`: framing, trailers, status mapping | 250 lines |
| `api` | typed calls on `catalog-proto` messages, adding the organisation header | 100 lines |
| `app` | the shell (header, sign-out), `/auth/session`, the sign-in redirect, navigation | 250 lines |
| `views/*` | search, resource page, graph with its table | 800 lines |
| `layout` | deterministic force-directed layout (Fruchterman–Reingold) | 150 lines |
| `format` | values, times and kind colours as text | 80 lines |

Each view redraws itself from data when that data changes; there is no
reactive layer. A navigation counter drops answers that arrive after the
person has moved on.

`catalog-proto` gets a default feature `services`. Turned off, it
generates only the prost messages, without tonic's client and server code,
and the UI uses it that way.

## Dependencies

| Crate | Why |
|---|---|
| `wasm-bindgen` | calls between Rust and the browser |
| `wasm-bindgen-futures` | `async` over browser promises (`fetch`) |
| `web-sys` | DOM, `fetch`, History, storage: only the features used |
| `js-sys` | `Uint8Array`, `Date` |
| `prost`, `prost-types` | protobuf (already used) |
| `catalog-proto` (without `services`) | the API's messages (ours) |

Nothing else. In particular: no UI framework, no JavaScript packages, no
bundler. The build tool `wasm-bindgen-cli` must match the `wasm-bindgen`
version exactly; CI pins both.

## Build and delivery

```
cargo build -p catalog-ui --release --target wasm32-unknown-unknown
wasm-bindgen --target web --no-typescript --out-dir crates/catalog-ui/dist \
  target/wasm32-unknown-unknown/release/catalog_ui.wasm
wasm-opt -Oz …   # optional, binaryen; skipped when not installed
```

The UI's build script (`crates/catalog-ui/build.sh`) runs these, checks the
CLI's version against `Cargo.lock`, and renames assets to content-hashed
names, writing them into `index.html` and `boot.js` (which loads the module,
so the page has no inline script). `catalog-server` built with `--features ui`
embeds `dist/` (`include_bytes!`, a generated path → bytes table). The
release image's build stage runs the UI build before the server build, so
the one image serves both.

Targets: under 400 KB of compressed WebAssembly, and first screen
under 1 second on a warm cache.

## Accessibility and limits

- Every view is reachable by keyboard. The graph has its table equivalent,
  and focus order follows the reading order.
- Colours meet WCAG AA contrast. Kinds are told apart by label as well as
  colour.
- The UI works in current Firefox, Chromium and Safari. It needs no
  JavaScript beyond the generated `wasm-bindgen` glue.
- Without WebAssembly, `index.html` shows a short notice.
