# 14: Do the probe source maps resolve to the original sources?

Ticket: [14-probe-source-map-analysis](../issues/14-probe-source-map-analysis.md)

## Scope and method

- Input: the probe outputs of tickets 12 and 13 in `~/Documents/DEV/nitro-probes/` (`$P` below). I did not change them.
- Consumer: `@jridgewell/trace-mapping` 0.3.31, in `$P/_sourcemap-check/` (scripts and a `README.md` there).
- `check-frames.mjs` finds the `new Error(` of each probe throw in the final output, maps it with `originalPositionFor`, and resolves the source relative to the folder the map was built in. The original location is the copy path with `outputs/<variant>/output` replaced by `.output` (or `.vercel/output`). Results: `$P/_sourcemap-check/frames.json`.
- `check-sources.mjs` checks every final server map: does each `sources` entry resolve on disk, and is it `virtual:`, a query id, or an intermediate build file? Results: `sources.json`.
- `check-columns.mjs` tests column shifts (claim 2).
- One new variant: `$P/_sourcemap-check/variants/v3-vite8-debugids/` (claim 3). Command: `./build.sh` there. Probe outputs were not rebuilt.
- Positions below: line 1-based, column 0-based (trace-mapping style). Node prints 1-based columns, so Node `4:9` = `4:8` here.

## Short answer

- Every variant with server maps on maps the throw back to the original file and line. This is true for the v3 CLI (rolldown), Vite 8, Vite 7, v2, all three presets, `"hidden"`, minify, and Nuxt 4 (Nitro 2 and 3) and Nuxt 5. Double bundling in plugin mode chains to `src/`, not to `node_modules/.nitro/vite/services`.
- Two host frameworks fail. In SolidStart 1, the final maps stop at `.vinxi/build/*.js`. In SolidStart 2, the `_ssr/ssr.mjs` frame has no mapping, and the route chunk maps to the wrong line (`1:0`, not `2:8`).
- No final server map has `sourcesContent` by default. Only `sourcemapMinify: false` with rolldown or Vite 8 keeps it.
- No server map is in `public/`. But client maps in `public/` carry the full source of server function files in `sourcesContent` (TanStack Start, SolidStart 1).
- Native `//# debugId=` comments survive minify and match the map. A debug ID from the `ssr` service build does not survive as a comment. A Sentry snippet survives with the stale ID, and that ID does not match the final file.
- The line-1 column shift from `nitro:server-main` (research 04, finding 12) does not occur.

## Per-variant results

"Maps?" = the consumer maps the throw site to the expected original file and line. `sourcesContent` = for the source of the hit. Debug ID: "comment = map" means the `//# debugId=` value equals the map `debugId`. `-default` variants (no maps) are collapsed into one row. Full table: `$P/_sourcemap-check/table.md`.

| variant | maps? | frame → original | `sources` sample | `sourcesContent` | debug ID | notes |
| --- | --- | --- | --- | --- | --- | --- |
| all v3 `-default` (v3-cli, v3-vite8, v3-vite7, 3 presets), solidstart2 `nitro-default`/`vite-sourcemap`, tanstack-start `nitro-default`/`vite-sourcemap`, v3-vite8 `viteroot-sourcemap` | no | no `.map` next to the chunk | - | - | none | maps off |
| v3-cli node-server / vercel / cloudflare-module `-sourcemap`, `-sourcemap-hidden` | yes | `_chunks/boom.mjs:4:7` → `server/utils/boom.ts:4:8` | `../../../server/utils/boom.ts` | absent | none | vercel map in `functions/__server.func` |
| v3-cli `-sourcemap-full` | yes | same | same | present | none | |
| v3-cli `-sourcemap-minify` | yes | `_chunks/boom.mjs:1:47` → `boom.ts:4:12` | same | absent | none | minifier writes `throw Error(t)`, so the column is on `Error` |
| v3-cli `-sourcemap-minify-debugids`, `cloudflare-module-sourcemap-debugids` | yes | as above | same | absent | comment = map (7 of 7) | |
| v3-vite8 `vite-build-*-sourcemap` (3 presets), `nitro-build-node-server-sourcemap` | yes | `_chunks/boom.mjs:4:7` → `server/utils/boom.ts:4:8`; `_ssr/ssr.mjs:7:7` → `src/ssr-boom.ts:4:8` | `../../../src/ssr-boom.ts`, `../../../src/entry-server.ts` | absent | none | 0 intermediate sources |
| v3-vite8 `vite-build-node-server-sourcemap-full` | yes | same | same | present | none | |
| v3-vite7 `-sourcemap`, `-sourcemap-full`, `-full-rollup-exclude-false` | yes | `_chunks/boom.mjs:3:8` → `boom.ts:4:8`; `_ssr/ssr.mjs:5:8` → `src/ssr-boom.ts:4:8` | same | absent in all 3 | none | |
| v2-cli node-server `-default`, `-sourcemap-hidden` | yes | `chunks/_/boom.mjs:3:8` → `boom.ts:4:8` | `../../../../server/utils/boom.ts` | absent | none | v2 maps on by default |
| v2-cli cloudflare-module (3 variants) | yes | `chunks/_/boom.mjs:1:1596` → `boom.ts:4:8` | same | absent | `-debugids`: comment = map (6 of 6) | |
| wrangler v2 out (6 runs) | yes | `index.js:44:8` → `inputs/<name>/server/utils/boom.ts:4:8` | `../../../inputs/v2-debugids/server/routes/index.ts` | present (7 of 7) | none (input had 6) | absolute `sourceRoot` |
| wrangler v3 out (6 runs) | yes, through `.output/server` maps | out JS is byte-identical to `.output/server` | - | - | `-debugids`: comment kept, map stays in `.output/server` | no `.map` in `--outdir` |
| nuxt4-nitro2 `server-true`, `server-hidden` | yes | `chunks/routes/api/boom.mjs:16:8` → `server/api/boom.ts:2:8`; `chunks/build/pages-*.mjs:30:37` → `app/pages/index.vue:4:8` | `../../../../../server/api/boom.ts` | absent | none | Nuxt joins the maps, not Nitro 2 |
| nuxt4-nitro3 `server-true`, `server-hidden` | yes | `_routes/api/boom.mjs:4:7` → `server/api/boom.ts:2:8`; `_build/pages-*.mjs:8:35` → `app/pages/index.vue:4:8` | `../../../../server/api/boom.ts` | absent | none | |
| nuxt5 `server-true`, `server-hidden` | yes | `_routes/api/boom.mjs:4:7` → `server/api/boom.ts:4:8`; `_ssr/pages-*.mjs:10:35` → `app/pages/index.vue:4:8` | `../../../app/pages/index.vue` | absent | none | 6 sources point into `.nuxt/vite/services/ssr` |
| solidstart1 `vite-default`, `vite-sourcemap` | no | `chunks/build/ssr.mjs:162:8` → `.vinxi/build/ssr/index.js:1:3988` (5 of 5 hits stop in `.vinxi/build`) | `../../../../.vinxi/build/ssr/index.js` | absent | none | intermediate maps exist only in `vite-sourcemap` |
| solidstart2 `nitro-sourcemap` | no | `_ssr/ssr.mjs:7475:7` → no mapping; `_ssr/boom-*.mjs:3:7` → `src/routes/api/boom.ts?pick=GET&lang.ts:1:0` (expected `2:8`) | node_modules files only (13) | absent | none | service map is correct (see finding 4) |
| tanstack-start `nitro-sourcemap` | yes | `_ssr/boom-*.mjs:17:7` → `src/lib/boom.ts?tss-serverfn-split:4:8`; `_ssr/router-*.mjs:44:7` → `src/routes/api/boom.ts:7:14` | `../../../src/lib/boom.ts?tss-serverfn-split` | absent | none | |
| new: v3-vite8-debugids `ssr-debugids` | yes | `_ssr/ssr.mjs:7:7` → `src/ssr-boom.ts:4:8` | `../../../src/ssr-boom.ts` | absent | snippet only, stale `ssr` ID | finding 3 |
| new: v3-vite8-debugids `ssr-and-nitro-debugids` | yes | same | same | absent | comment = map, plus a stale snippet with another ID | finding 3 |

## Claims from research wave 1

### 1. Server maps off by default, `sourcesContent` removed, `_libs/*` maps empty: confirmed

- All 13 v3 `-default` variants have 0 `.map` files (`$P/STANDALONE-PROBES-SUMMARY.md`; `sources.json` has no maps for them).
- `sourcesContent` is absent for the hit source in every final server map except `-sourcemap-full` with rolldown or Vite 8 (`frames.json`, field `map.sourcesContentForHit`).
- Empty `mappings`: 2 to 3 maps per rolldown variant, 6 with Vite 7 (`sources.json`, `emptyMappings`). With `sourcemapMinify: false`: 0 with rolldown and Vite 8, 1 with Vite 7 (`_libs/crossws.mjs.map`, `sources: []`).
- Vite 7 keeps `sourcesContent` absent in both `-full` variants, so research 04 finding 7 holds.

Sentry relevance: the SDK must set `sourcemap` and `experimental.sourcemapMinify: false`. With Vite 7 it must also fix `sourcemapExcludeSources` in `build:config`, or Sentry shows no context lines.

### 2. `nitro:server-main` shifts line 1 of `index.mjs`: refuted

The prepended statement is on its own line 1 in unminified output, in all builders (`head -c 200 .../index.mjs`: line 1 is `globalThis.__nitro_main__ = import.meta.url;`, imports start on line 2). The map has no segment on line 1, and the first mapped line is 8 (rolldown) or 12 (Vite 7). With `minify: true`, the minifier runs after the plugin: the prefix is minified too (`globalThis.__nitro_main__=import.meta.url;`), and the map is correct.

`check-columns.mjs` compares the token at each generated column plus offset k with the token at the original position:

| variant, file | comparable segments | k = 0 | k = 44 | k = 45 | k = -44 | k = -45 |
| --- | --- | --- | --- | --- | --- | --- |
| v3-cli `-sourcemap`, `index.mjs` | 1136 | 1128 | 2 | 4 | 60 | 55 |
| v3-cli `-sourcemap-minify`, `index.mjs` line 1 | 1074 | 563 | 0 | 1 | 0 | 2 |
| v3-vite8 `-sourcemap`, `index.mjs` | 1412 | 1389 | 3 | 4 | 65 | 72 |
| v3-vite7 `-sourcemap`, `index.mjs` | 1409 | 1092 | 2 | 3 | 75 | 61 |

In the minified file, the other 511 segments are mangled local names. They match at no offset.

Sentry relevance: no SDK workaround is necessary for frames in `index.mjs`.

### 3. `nitro:service-sourcemap` chains the `ssr` maps; does an `ssr` debug ID survive? Chaining confirmed, debug ID: comment lost, snippet stale

Chaining: in v3-vite8 and v3-vite7, `_ssr/ssr.mjs` maps to `src/ssr-boom.ts:4:8`, and 0 final `sources` point into `node_modules/.nitro/vite/services` (`sources.json`, `intermediate: 0`). Nuxt 5 and TanStack Start chain the same way.

Debug IDs, new variant `$P/_sourcemap-check/variants/v3-vite8-debugids/` (rolldown `sourcemapDebugIds` in the `ssr` environment, plus the snippet body from `packages/bundler-plugins/src/core/index.ts:97-100` appended to each `ssr` chunk):

- Service output `services/ssr/index.js` has `//# debugId=57c4c2b8-…` = map `debugId`, and the snippet with ID `b42ad74d-…`.
- Final `_ssr/ssr.mjs` (`ssr-debugids`): no `//# debugId=` comment, map has no `debugId`. The snippet is still there with `b42ad74d-…`. Rolldown keeps it because it has side effects.
- Final `_ssr/ssr.mjs` (`ssr-and-nitro-debugids`, nitro environment also has `sourcemapDebugIds`): comment `482e38bc-…` = final map `debugId`, and the stale snippet registers `b8bae229-…`, the ID of the `ssr` build.
- The stale ID points to the service map, which describes another file. The final frame `_ssr/ssr.mjs:7:7` looked up in the service map gives `null`. The frame `13:2` gives `entry-server.ts:14:6`, but Node with `--enable-source-maps` reports `entry-server.ts:13:9` (`outputs/*/runtime.txt`).

Sentry relevance: a Sentry plugin that injects debug IDs into Vite service environments puts a wrong ID on the final server chunks. Inject only in the bundler run that writes `.output/server` (the `nitro` environment).

### 4. Nitro v2 does not read input maps, so SolidStart 1 and Nuxt 4 + Nitro 2 maps stop at intermediate code: partly

- SolidStart 1: confirmed. All 5 throw hits in both variants map to `.vinxi/build/...js:1:<col>` (`frames.json`). 12 final `sources` point into `.vinxi/build` (`sources.json`). The intermediate maps (only in `vite-sourcemap`) map the same positions on to `src/lib/boom.ts:4:8` and `src/routes/api/boom.ts:2:8`. So the data exists, but no plugin joins the maps. In `vite-default`, the intermediate files have no maps, so no chain is possible.
- Nuxt 4 + Nitro 2: refuted for the result. Both throws map to `server/api/boom.ts:2:8` and `app/pages/index.vue:4:8`. Nuxt joins the maps with its own `nuxt:sourcemap-import` load hook (`$P/_sources/npm/_nuxt_vite-builder_4.7.1/package/dist/index.mjs:2330`, research 10).
- A small rest stays intermediate in all Nuxt variants: 4 sources (Nuxt 4) or 6 (Nuxt 5) point into `.nuxt/dist/server/_nuxt/*-styles.*.mjs` or `.nuxt/vite/services/ssr/_nuxt/entry-*.js`. Those files have no map.

Sentry relevance: for SolidStart 1, the SDK must join the `.vinxi/build` maps into the final maps (and turn on Vite server maps), or frames show minified `.vinxi/build` code. Nuxt needs no extra work.

### 5. Server function IDs with a query reach `sources`: confirmed (where maps chain)

- TanStack Start: final `_ssr/boom-*.mjs.map` has `../../../src/lib/boom.ts?tss-serverfn-split`, and the frame maps to it at `4:8`. `?tsr-split=component` is in the router chunk map.
- SolidStart 2: final `_ssr/boom-*.mjs.map` has `../../../src/routes/api/boom.ts?pick=GET&lang.ts`.
- SolidStart 1: `?tsr-directive-use-server=` and `?pick=GET` are only in the `.vinxi/build` maps. The final maps do not reach them (claim 4).
- Nuxt: no query sources.

Sentry relevance: a symbolicated frame keeps the query in its file name. This can break in-app rules and source code links, and an upload tool that reads files from disk must strip the query first.

### 6. v2 `cloudflare-module` + wrangler bundles again: do maps and debug IDs still match? Maps yes, debug IDs no

- Wrangler v2 out: `index.js:44:8` maps to `server/utils/boom.ts:4:8`, through Nitro's maps. `sourcesContent` 7 of 7. The map has an absolute `sourceRoot` (`…/wrangler-dry-run/results/v2-debugids/out`). Two sources are Nitro output files (`.output/server/chunks/nitro/nitro.mjs`, `.output/server/index.mjs`), because their Nitro maps have empty `mappings`.
- The input had 6 `//# debugId=` comments. `out/index.js` has 0, and the wrangler map has no `debugId` field.
- The deployed file is `index.js`. The Nitro maps in `.output/server` describe chunks that do not deploy.
- Wrangler v3 out: byte-identical to `.output/server` (`cmp` of `_chunks/boom.mjs`: same), `//# debugId=` kept, no `.map` in `--outdir`. The `.output/server` maps stay valid.

Sentry relevance: for v2 + wrangler, upload the wrangler output and its map, not `.output/server`, and inject debug IDs after wrangler (or none). For v3, upload from `.output/server`.

### 7. Native `sourcemapDebugIds`: does `//# debugId=` survive minify? Confirmed

`node-server-sourcemap-minify-debugids`: 7 of 7 JS files have a comment equal to the map `debugId` (`sources.json`, `dbg=7/7`). Also 7 of 7 in `cloudflare-module-sourcemap-debugids` and 6 of 6 in v2 `cloudflare-module-debugids`. No `_sentryDebugIds` snippet, so no runtime registry (research 07).

New fact: rolldown debug IDs come from the content. `_chunks/boom.mjs` in `v3-cli/.../cloudflare-module-sourcemap-debugids` and in the new `v3-vite8-debugids` variant are byte-identical (`cmp`), and both have debug ID `826207ec-1c0a-4776-8627-379c557811ea`.

Sentry relevance: native debug IDs are safe after minify, but the SDK still needs a runtime snippet. Identical files in two builds or two projects get the same ID.

## Other findings

### 8. `sources` resolve on disk, except virtual and intermediate ids

In all final server maps of the standalone probes, every non-`virtual:` source resolves relative to the map's original folder (`sources.json`: for example v3-cli `-sourcemap` 28 of 28, v2 40 of 40). Nitro 3 writes virtual modules as `virtual:#nitro/virtual/*`. Nuxt 4 + Nitro 2 writes Nuxt virtual ids as relative paths that are not files, for example `../../../../virtual:nuxt:%23build%2Fnuxt.config.mjs`.

Sentry relevance: an upload or `sourcesContent` fill step must skip `virtual:` and the Nitro 2 `../virtual:` form.

### 9. No server map in `public/`, but client maps hold server function source

Public maps exist only for client builds: Nuxt (5 per variant, `sourcemap.client: true` in the probe), SolidStart 1 and 2 and TanStack Start with Vite `build.sourcemap: true`, and v3-vite8 `viteroot-sourcemap` (1). None of them has a server chunk in `sources`.

But the client map `public/assets/index-*.js.map` (TanStack Start) and `public/_build/assets/index-*.js.map` (SolidStart 1) list `src/lib/boom.ts`, and their `sourcesContent` holds the full original file, including the server function body (`throw new Error('probe: server function error')`). The client JS does not hold that text (`grep -rl` finds it only in the `.map` files).

Sentry relevance: deleting client maps after upload matters more here: until then, the public maps show server function code.

### 10. SolidStart 2 + Nitro 3: final maps are wrong, the service maps are correct

- Service map `services/ssr/_build/assets/boom-*.js.map` maps the throw to `src/routes/api/boom.ts:2:8`. The final `_ssr/boom-*.mjs.map` (`mappings: ";;CAAA,MAAA,IAAgBA,MAAM,2BAAA;AACpB"`) maps the same `throw` to `1:0`, one line too early.
- Service `index.js.map` has 59 sources, including `src/lib/boom.ts`. Final `_ssr/ssr.mjs.map` has 13 sources, all in `node_modules`, so `sourcemapMinify` empties its `mappings`. The server function frame then has no mapping.
- TanStack Start, on the same Nitro and Vite versions, chains correctly. The cause is not known. A SolidStart plugin that transforms the service files again in the `nitro` environment, without a correct map, is a candidate.

Sentry relevance: SolidStart 2 server errors stay unmapped, or map to the wrong line, even when the SDK turns on maps.

## Open questions / new question candidates

- SolidStart 2: which plugin breaks the chain in the `nitro` environment (finding 10)? Does it happen without the `?pick=` query?
- Plugin mode: how should a Sentry plugin keep debug ID injection out of Vite service environments (finding 3)? Does the TanStack Start SDK inject into the `ssr` environment today?
- Content-based rolldown debug IDs (finding 7): does Sentry handle one debug ID that arrives in two releases or two projects? This fits the "Build determinism" item in the map.
- Client maps with server function source (finding 9): does any SDK delete client maps from `output.publicDir` for TanStack Start and SolidStart?
- Not checked: frames inside `_libs/*` (empty `mappings`) and their `in_app` value, real deploys (Vercel runtime remap is ticket 22).
