# 22: Does the Vercel runtime change stack traces or init options for Nitro output?

Ticket: [22-vercel-runtime-remap](../issues/22-vercel-runtime-remap.md)

## Answer

Yes, it changes stack traces. When Nitro writes `shouldAddSourcemapSupport: true` (v3 `vercel` preset with `sourcemap` on), the Vercel launcher starts Node with `--enable-source-maps`. `Error.stack` then has original `.ts` files and lines before any SDK code reads it. The paths are odd: `/server/utils/thrower.ts:11:10`, an absolute path with no `file://`, that exists neither on the build machine nor in the function. Remove the flag and the same files give generated frames (`file:///var/task/_routes/stack.mjs:4:25`), the same as a local `node` run without flags.

Init options work. `NODE_OPTIONS=--import ./init.mjs` runs in the function, from a project env var and from `.vc-config.json` `environment` (Nitro `vercel.functions.environment`). The preload runs before Vercel's launcher, before `index.mjs`, and before every chunk and external, as on a local `node --import` run. The dynamic entry wrapper (init, then top-level `await import()` of the server entry) also works on Vercel, with the same order as the local run in research 21.

I deployed 6 variants to one Hobby project, `nitro-vercel-remap-probe`, sent a few requests to each, and deleted the project after (`DELETE /v9/projects/nitro-vercel-remap-probe?slug=sigrid-huemers-projects` gave `204` at 2026-12-17T12:50Z, a later `GET` gave `not_found`).

## Setup

- Probe: `~/Documents/DEV/nitro-probes/nitro-vercel-remap-probe/` (below: `R`). `nitro@3.0.261211-rc`, `rolldown@1.5.1`, local Node 24.22.3. Vercel runtime `nodejs24.x`, which reported Node `v24.24.0`. `README.md` lists the variants.
- Route `server/routes/stack.ts` calls `makeError()` in `server/utils/thrower.ts` and returns `err.stack`, `process.execArgv`, `process.argv`, `process.sourceMapsEnabled`, `Error.prepareStackTrace` source, `cwd`, `NODE_OPTIONS`, and the `[order]` markers. Middleware, plugin and fake packages are the ones from research 21 (`order-mw-esm`, `order-mw-cjs`, externals `order-ext-cjs` and `order-ext-esm`, `order-plugin-esm`).
- The preload file `R/order/preload.mjs` (copied to `__server.func/init.mjs`) installs a `Module._load` wrapper and a `module.registerHooks` resolve hook and logs what they see.
- Deploy: `vercel deploy --prebuilt --prod --yes --force --scope sigrid-huemers-projects` from `R` (`R/deploy-variant.sh`). Replies: `R/outputs/<variant>/vercel-req*.json`. Runtime logs, filtered to `[order]` and `[probe]` lines: `R/outputs/vercel-logs-filtered.txt`.
- Local comparison: `R/local-vercel-harness.mjs` imports the same `__server.func/index.mjs` and calls its `fetch`. A `node-server` build of the same app runs with `node index.mjs`. Logs: `R/outputs/<variant>/local-*.log`.
- Docs and Vercel source: read by a helper agent. Links per finding.

## Findings

### A. Stack traces

**F1. `shouldAddSourcemapSupport: true` makes the launcher add `--enable-source-maps`. Nothing else in the process changes.**

| variant | `.vc-config.json` flag | `--enable-source-maps` in `execArgv` | `process.sourceMapsEnabled` | first frame |
| --- | --- | --- | --- | --- |
| `vercel-sm-on` | `true` | yes | `true` | `innerMake (/server/utils/thrower.ts:11:10)` |
| `vercel-sm-on-noflag` (same files, flag removed) | absent | no | `false` | `innerMake (file:///var/task/_routes/stack.mjs:4:25)` |
| `vercel-sm-off` | absent | no | `false` | `innerMake (file:///var/task/_routes/stack.mjs:4:25)` |

`execArgv` with the flag (`R/outputs/vercel-sm-on/vercel-req1.json`):

```
--expose-gc --max-http-header-size 81920 --no-experimental-detect-module --no-experimental-require-module
--max-semi-space-size=34 --max-old-space-size=1844 --max-http-header-size=131072 --enable-source-maps
--disable-warning=DEP0040
```

`process.argv` is `["/var/lang/bin/node", "/opt/rust/nodejs.js"]`. `Error.prepareStackTrace` is Node's own `ErrorPrepareStackTrace` in all variants, so no `source-map-support` package is active. A 2023 Vercel trace showed a `/var/task/___vc/__sourcemap_support.js` shim ([vercel/vercel d628880](https://github.com/vercel/vercel/commit/d62888094236c6f2afdc34a5db2f098adf575470)). The runtime of 2026-12 no longer works that way. The docs say only "Enables source map support for stack traces at runtime", default `false` ([Build Output API primitives](https://vercel.com/docs/build-output-api/primitives)). The launcher code is not public ([vendor README](https://github.com/vercel/vercel/blob/1171826449869b98c484b5932583f70cace3f924/internals/cli-core/src/util/describe/vendor/README.md)). Nitro sets the flag only when `sourcemap` is truthy (`_sources/git/nitro-v3/src/presets/vercel/build-output.ts:33`).

Sentry relevance: a Sentry integration that turns on server `sourcemap` for upload also turns on runtime remapping on Vercel, so the SDK reads already-mapped frames.

**F2. Remapped frames get root-relative paths from the map `sources`, not real files.**

The route map has `sources: ["../../../../../server/utils/thrower.ts", ...]`, relative to `.vercel/output/functions/__server.func/_routes/` (`R/outputs/vercel-sm-on/vercel-output/functions/__server.func/_routes/stack.mjs.map`). At run time the file is `/var/task/_routes/stack.mjs`. Five `..` steps from there stop at `/`, so Node prints `/server/utils/thrower.ts`. Full stack on Vercel (`vercel-sm-on/vercel-req1.json`, same text in the runtime log at `12:46:49.351Z`):

```
Error: probe error route
    at innerMake (/server/utils/thrower.ts:11:10)
    at makeError (/server/utils/thrower.ts:16:10)
    at <anonymous> (/server/routes/stack.ts:9:15)
    at p.then.promise (file:///var/task/_libs/h3+rou3+srvx.mjs:798:49)
```

Lines and columns are the same as a local `node --enable-source-maps` run of the same files (`vercel-sm-on/local-enable-source-maps.log`: `thrower.ts:11:10`, `16:10`, `stack.ts:9:15`). Line 11 and not line 10 is a map fact, not a runtime fact: rolldown merges `const err = new Error(...); return err;` into one `return new Error(...)`. Library frames stay generated (`_libs/h3+rou3+srvx.mjs:798:49`), because Nitro writes library chunk maps with empty `mappings` (research 04). Locally, the remapped path is absolute on the build machine. Plain `node` gives the generated frame `stack.mjs:4:25`, with or without maps on disk (`node-server-sm-on/local-plain.log`, `vercel-sm-on/local-plain.log`).

Sentry relevance: with the flag, Sentry gets frames whose `filename` is `/server/...`. No file exists at that path, so `ContextLines` finds nothing, and the frame no longer names the deployed file that the uploaded maps belong to. Whether the debug ID lookup still matches is not tested (see open questions).

**F3. A user can turn the flag off with `vercel.functions.shouldAddSourcemapSupport: false`.**

Nitro spreads `nitro.options.vercel?.functions` after its own default (`build-output.ts:33-34`). A local build with `sourcemap: true` and that option writes `"shouldAddSourcemapSupport": false` and still writes the `.map` files (`R/outputs/vercel-sm-on-override-false/`). I did not deploy this build. The deployed `vercel-sm-on-noflag` variant had the key removed, and the docs give `false` as the default, so `false` very probably gives the F1 "no flag" result.

Sentry relevance: a Sentry Nitro integration that needs server maps for upload can keep maps on and stop runtime remapping with one config key. That is a choice: without it, Vercel runtime logs show original frames.

### B. `NODE_OPTIONS` and `--import`

**F4. `NODE_OPTIONS=--import ./init.mjs` runs in the function, from a project env var and from `.vc-config.json` `environment`.**

Project env var (`vercel-import-flag`, set with `POST /v10/projects/.../env`, removed after) and `.vc-config.json` `environment` (`vercel-vcconfig-env`, written by Nitro from `vercel.functions.environment`) give the same order. Reply of `vercel-vcconfig-env/vercel-req1.json`, `order` list:

```
>>> PRELOAD init.mjs body (--import), cwd=/var/task url=file:///var/task/init.mjs argv1=/opt/rust/nodejs.js
hook ESM resolve saw file:///var/task/index.mjs
hook ESM resolve saw ./_libs/order-mw-esm.mjs
hook ESM resolve saw ./_libs/order-mw-cjs.mjs
hook ESM resolve saw order-ext-cjs
hook ESM resolve saw order-ext-esm
hook ESM resolve saw ./_libs/order-plugin-esm.mjs
lib order-mw-esm (bundled ESM, imported by middleware)
hook Module._load saw /var/task/node_modules/order-ext-cjs/index.js
hook ESM resolve saw /var/task/node_modules/order-ext-cjs/index.js
lib order-ext-cjs (EXTERNAL CJS via traceDeps, imported by middleware)
lib order-ext-esm (EXTERNAL ESM via traceDeps, imported by middleware)
```

The runtime log has the same lines for `vercel-import-flag` at `2026-12-17T12:47:58.227Z` (`R/outputs/vercel-logs-filtered.txt`). The preload runs before the launcher `/opt/rust/nodejs.js` itself, with `cwd` `/var/task`. `./init.mjs` resolves against `cwd`, and the `.func` dir contents sit in `/var/task`. The local run with `NODE_OPTIONS` in the func dir has the same order (`vercel-import-flag/local-node-options.log`). `NODE_OPTIONS` is not in `execArgv`, but `process.env.NODE_OPTIONS` has the value. The docs name only `NODE_OPTIONS=--experimental-require-module` ([advanced Node.js configuration](https://vercel.com/docs/functions/runtimes/node-js/advanced-node-configuration)), and `NODE_OPTIONS` is not on the [reserved list](https://vercel.com/docs/environment-variables/reserved-environment-variables). No doc mentions `--import`.

Sentry relevance: on Vercel, a build can emit `init.mjs` into `__server.func` and set `vercel.functions.environment.NODE_OPTIONS` itself. That gives the full `--import` result of research 21 F8 (all hooks see all externals) with no user step. It replaces a user `NODE_OPTIONS` from that place, so it must merge with an existing value.

**F5. The launcher's own flags override some Node options from `NODE_OPTIONS`.**

The launcher passes `--no-experimental-require-module` and `--no-experimental-detect-module` on the command line (F1 `execArgv`). Node docs: "Options on the command line take precedence over options passed in `NODE_OPTIONS`" ([Node CLI, NODE_OPTIONS](https://nodejs.org/api/cli.html#node_optionsoptions)). So the documented `NODE_OPTIONS=--experimental-require-module` very probably has no effect today. A community report found the same flag in `execArgv` ([community.vercel.com](https://community.vercel.com/t/does-serverless-function-supports-require-esm-on-node-22/26471)). I did not test that flag. `--import` has no `--no-` form on the command line, so it is not affected.

Sentry relevance: `require(esm)` is off in Vercel functions. A preload or init that `require()`s an ESM-only package fails there, even on Node 24.

### C. Dynamic entry wrapper

**F6. The dynamic entry wrapper with top-level `await import()` works on Vercel, and init runs before all dependency code.**

`vercel-wrapper-dynamic` (`sourcemap: true`): `index.mjs` has the bundled init and `(await import("./_chunks/vercel.web.mjs")).default` (`R/outputs/vercel-wrapper-dynamic/vercel-output/functions/__server.func/index.mjs:11`). On Vercel it answered `200`. Its `order` list (`vercel-wrapper-dynamic/vercel-req1.json`):

```
lib order-init-esm body (stands in for @sentry/node)
app order/init.mjs body (bundled init file)
>>> SENTRY INIT called from order/init.mjs
hook ESM resolve saw ../_libs/order-mw-esm.mjs
hook ESM resolve saw ../_libs/order-mw-cjs.mjs
hook ESM resolve saw order-ext-cjs
hook ESM resolve saw order-ext-esm
hook ESM resolve saw ../_libs/order-plugin-esm.mjs
lib order-mw-esm (bundled ESM, imported by middleware)
hook Module._load saw /var/task/node_modules/order-ext-cjs/index.js
```

This is the same order as the local harness run (`vercel-wrapper-dynamic/local-plain.log`) and research 21 F6. Remapping still works with the wrapper (`thrower.ts:11:10` in the same reply). The launcher must load the handler with `import()`: it runs with `--no-experimental-require-module`, and `require()` of a module with top-level `await` fails in Node anyway. Vercel does not document top-level `await` for Node functions. `vc dev` loads the handler with `await import(id)` ([serverless-handler.mts L97](https://github.com/vercel/vercel/blob/1171826449869b98c484b5932583f70cace3f924/packages/node/src/serverless-functions/serverless-handler.mts#L97)).

Sentry relevance: on Vercel, an SDK can choose the wrapper (no env var, works in the bundle) or `NODE_OPTIONS` (F4). Both run init before every library. The wrapper re-exports only `default`, which is all the `vercel.web` entry exports.

### D. Probe caveat

**F7. The production alias can send a function request to the previous deployment's warm instance for some seconds after the switch.**

`vercel-import-flag` request 1 came after the alias served the new static `variant.txt`. Its reply had no preload and `NODE_OPTIONS: null`, and its `order` count (13) went on from the `vercel-sm-off` instance (`12:47:25` log lines 11 and 12, then `12:48:01.069Z` line 13). Request 2 hit the new deployment (`order` count 20, preload first). From then on the probe wrote a marker file into the function and waited until `/stack` returned it (`R/deploy-variant.sh`).

Sentry relevance: low. For probes and E2E tests on Vercel, check a marker in the function reply, not a static file, before you read results.

## Summary table

| Question | Vercel result | Local `node` result of the same build |
| --- | --- | --- |
| (a) maps on, flag on | `--enable-source-maps`, frames `/server/utils/thrower.ts:11:10` | plain: `stack.mjs:4:25`; with the flag: `<project>/server/utils/thrower.ts:11:10` |
| (a) maps on, flag off | `stack.mjs:4:25` | `stack.mjs:4:25` |
| (a) maps off | `stack.mjs:4:25` | `stack.mjs:4:25` |
| (b) `NODE_OPTIONS=--import ./init.mjs` | runs first, hooks see every chunk and external | same |
| (c) wrapper with `await import()` | `200`, init before all libs | same |

## Open questions

- Does the Sentry debug ID lookup still work with `--enable-source-maps`? The injected snippet keys `_sentryDebugIds` by its own `new Error().stack`. If Node remaps that stack, or the event frames, to `/server/...`, the file name keys and the event frames can stop matching. Needs a real `@sentry/node` + bundler plugin build on Vercel.
- What does Sentry server-side processing do with a frame that is already mapped, with `abs_path` `/server/utils/thrower.ts` and no debug ID? Does it try to map it again?
- Does `vercel.functions.shouldAddSourcemapSupport: false` on a real deploy give the "no flag" result (F3, build checked only)?
- Nitro v2 (`nitropack`) never sets the flag (research 06 F14), and `@vercel/node` sets it only when it compiles TS. Do other Vercel builders that Sentry users meet (`@vercel/backends`, which always sets it) give the same remapped frames?
