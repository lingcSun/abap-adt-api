[![npm](https://img.shields.io/npm/v/@lingc-sun/abap-adt-api?label=%40lingc-sun%2Fabap-adt-api)](https://www.npmjs.com/package/@lingc-sun/abap-adt-api)

# ADT - Abap Developer Tools client

This library simplifies access to the ADT REST interface.

Supports a good share of what Eclipse tools can do with a simple JS/TS interface.

Designed for general use, mostly used in [ABAP remote filesystem extension for visual studio code](https://github.com/marcellourbani/vscode_abap_remote_fs).

This is a fork of [marcellourbani/abap-adt-api](https://github.com/marcellourbani/abap-adt-api), published as [`@lingc-sun/abap-adt-api`](https://www.npmjs.com/package/@lingc-sun/abap-adt-api). Version numbers track the upstream tag they are based on (`10.1.3` = upstream `10.1.2` + fork additions), so the dependency range always reads as "some upstream version plus the fork's changes". The fork exists mainly to serve [`mcp-abap-adt`](https://github.com/lingcSun/mcp-abap-adt), an MCP server exposing ABAP ADT development workflows to LLM clients.

## Installation

```sh
npm install @lingc-sun/abap-adt-api
```

If you don't need the fork patches, the unscoped upstream package `abap-adt-api` is the original.

## Requirements

- Node.js 20.19.5+ or 22.15+. The package is CommonJS and loads Effect, which is ESM only, with `require`. Code bundled with Rolldown or esbuild has no such limit (esbuild's ESM output needs the usual `createRequire` banner)
- TypeScript: `moduleResolution` `bundler`, `node16` or `nodenext`. With `node10` (`"node"`) the Effect types can't be resolved, and with `skipLibCheck` the types that use them silently become `any`
- ESM: import the package as usual; deep imports need the extension, i.e. `abap-adt-api/build/utilities.js`

## Sample usage

```typescript
// create a client object
import { ADTClient } from "@lingc-sun/abap-adt-api"
const client = new ADTClient(
  "https://vhcalnplci.bti.local:44300",
  "developer",
  "mypassword"
)

const nodes = await client.nodeContents("DEVC/K", "$TMP")
```

## Fork changes

Behavioral patches on top of upstream, kept small and focused so they can be upstreamed. The session/ICM/dumps/test-crash patches were merged upstream via [PR #61](https://github.com/marcellourbani/abap-adt-api/pull/61); since `10.0.0` the fork tracks upstream's own session implementation and carries no behavioral patches. The one addition is `ADTClient.icfRequest`, proposed upstream as [PR #73](https://github.com/marcellourbani/abap-adt-api/pull/73):

```typescript
// request to a service of the ADT system other than ADT itself, sent with
// the client's session (login, CSRF token, cookies, stateful context)
const res = await client.icfRequest("/sap/bc/zadt_api/v1/probe", { method: "POST", body })
// { status: number, body: string } — every answer resolves, only
// authentication and session failures reject; paths on the ADT system only
```

## Effect

The library is built on [Effect](https://effect.website) (v4): responses are validated with Effect Schema and requests go through the Effect HTTP client. `ADTClient` keeps its promise API, `AdtEffect` exposes the same operations as effects with tagged errors (`AdtServerError`, `AdtCsrfError`, `AdtHttpError`, `AdtSessionError`, the original exception is the `cause`):

```typescript
import { Effect } from "effect"
import { AdtEffect } from "abap-adt-api"

const program = Effect.gen(function* () {
  const adt = yield* AdtEffect.AdtClientService
  return yield* adt.nodeContents("DEVC/K", "$TMP")
}).pipe(Effect.catchTag("AdtHttpError", e => Effect.die(e.cause)))

const AdtLive = AdtEffect.layerNode({
  url: "http://vhcalnplci.bti.local:8000",
  username: "developer",
  password: "mypassword"
}) // logs out when the layer is released

const nodes = await Effect.runPromise(Effect.provide(program, AdtLive))
```

- `AdtEffect.layer(config)` takes the Effect `HttpClient` from the context, i.e. `FetchHttpClient.layer` in a browser; `layerNode(config)` uses node:http(s) and honours `options.httpsAgent`
- `AdtEffect.fromClient(client)` / `AdtEffect.effectify(client)` wrap an existing `ADTClient`
- `ClientOptions.effectHttpClient` runs the promise API on any Effect `HttpClient`

## Testing

`npm test` runs Jest (with `--experimental-vm-modules`, Effect is ESM only). Unit/mock tests use sample data in `testdata/src/` and don't need a SAP system.

Integration tests require a live SAP system. Jest loads `setenv.js` (gitignored) at startup and aborts with a Validation Error when the file is missing, so copy `setenv_sample.js` → `setenv.js` and fill in credentials:

```javascript
// Minimum setenv.js
process.env.ADT_URL = "https://host:44300/"
process.env.ADT_USER = "developer"
process.env.ADT_PASS = "secret"
```

Tests skip gracefully while `ADT_URL` is unset. The shipped sample points at a placeholder host: copy it verbatim and the integration tests fail on connection errors — comment out its `ADT_URL` line to run only the mock tests. Tests use the `runTest(f)` helper from `src/test/login.ts` — it creates the client and calls `logout()` in a `finally` block. Set `ADT_ENABLE_ALL=YES` to enable destructive tests (create/delete objects, release transports).
