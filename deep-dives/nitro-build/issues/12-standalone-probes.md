# Build standalone Nitro probe apps and save their outputs

Type: task
Mode: AFK
Status: resolved
Blocked by: None
Skills: unslop

## Question

Build the standalone probes so that the analysis ticket can look at real output. In `~/Documents/DEV/nitro-probes/` (outside the repo, pnpm, pinned versions, one `README.md` per probe with versions and commands):

- Nitro 3.0.261211-rc, CLI mode: `node-server`, `vercel`, `cloudflare-module`.
- Nitro 3.0.261211-rc, plugin mode (Vite 8): the same three presets.
- nitropack 2.14.0, CLI mode: `node-server`.

Each probe has one route that throws, one dependency import, and source maps enabled. Keep each `.output` (copy per preset). Record the facts later tickets need: paths, file counts, whether `.map` files exist.

## Added after research wave 1

- Add Nitro v3 plugin mode with **Vite 7** (`node-server`): the source map research says Vite 7 forces `sourcemapExcludeSources: true`.
- Add **nitropack 2.14.0 `cloudflare-module`**, and run `wrangler deploy --dry-run --outdir <dir>` on it and on the v3 `cloudflare-module` output: v2 sets no `no_bundle`, so wrangler bundles again.
- Add a CLI mode variant where `vite.config` contains `nitro(`: `nitro build` then switches to the `vite` builder.
- Build each v3 probe once with `sourcemap: true` and once with the default (`false`).

## Answer

Done. I built 4 probe apps with 30 build variants, and ran 12 Wrangler dry runs. All builds passed. Everything is in `~/Documents/DEV/nitro-probes/` (outside the repo, pnpm 12.21.0, Node 24.22.1, exact versions in each `package.json` and lockfile, a `README.md` per probe).

**Overview:** `~/Documents/DEV/nitro-probes/STANDALONE-PROBES-SUMMARY.md` has one row per variant (bundler, JS and map counts, `sourceMappingURL`, `sourcesContent`, empty `mappings`, debug ID comments, public maps, service maps), the first runtime stack frame of each node-server variant, and the Wrangler results.

### What is where

| Probe | Versions | Variants (`<probe>/outputs/<variant>/`) |
| --- | --- | --- |
| `v3-cli/` | nitro 3.0.261211-rc, rolldown 1.5.1 | node-server, vercel, cloudflare-module, each `-default` and `-sourcemap`; node-server `-sourcemap-hidden`, `-sourcemap-full` (`sourcemapMinify: false`), `-sourcemap-minify`, `-sourcemap-minify-debugids`; `cloudflare-module-sourcemap-debugids` |
| `v3-vite8/` | nitro 3.0.261211-rc, Vite 8.4.4 (rolldown 1.5.0) | `vite build`: the 3 presets, each `-default` and `-sourcemap`; node-server `-sourcemap-full` and `-viteroot-sourcemap` (Vite root `build.sourcemap` only). `nitro build` with `nitro(` in `vite.config.ts`: `nitro-build-node-server-default` and `-sourcemap` |
| `v3-vite7/` | nitro 3.0.261211-rc, Vite 7.3.8 (rollup 4.71.1) | node-server `-default`, `-sourcemap`, `-sourcemap-full`, `-sourcemap-full-rollup-exclude-false` |
| `v2-cli/` | nitropack 2.14.0 (rollup 4.71.1) | node-server `-default` (v2 default is `sourceMap: true`), `-sourcemap-hidden`; cloudflare-module `-default`, `-debugids`, `-deployconfig` |
| `wrangler-dry-run/` | wrangler 4.170.0 | `results/<input>[-upload-source-maps]/` for 3 v3 and 3 v2 cloudflare-module outputs |

Each app has a route that throws through a helper (`server/utils/boom.ts:4:9`), a `/stack` route that returns the same `error.stack`, and imports `ms@2.1.3` (CJS). The Vite probes also have an `ssr` service (`src/entry-server.ts`, throw at `src/ssr-boom.ts:4:9`) and a small client build.

Each variant dir has: `build.log`, `hook-order.jsonl` (Nitro hooks, bundler hooks, Vite hooks per environment, in call order), `facts.json` and `facts.md` (inspected in the original place, so `sources` resolution is real), `output/` (copy of `.output` or `.vercel/output`). Plugin mode adds `services/` and `services-facts/`. node-server variants add `runtime-plain.txt` and `runtime-enable-source-maps.txt` (`/stack` output without and with `node --enable-source-maps`). Shared scripts: `_probe-tools/` (see its `README.md`).

### Facts for later tickets (no conclusions)

- **Default off (v3).** Every v3 `-default` variant has 0 `.map` files, in all 3 presets and all builders. nitropack 2 writes maps by default.
- **`sourcemap: true` (v3).** Every server chunk gets a `.map` and a `//# sourceMappingURL` comment, except `_runtime.mjs` with rolldown (Vite 7 maps it too). The JS counts in the summary include the client file in `public/assets/` of the Vite probes, which has no map. `sourcesContent` is absent in all maps. `_libs/*` maps have `mappings: ""` (rolldown: 2 to 3 maps; Vite 7: 6 maps, `_runtime.mjs.map` too). `index.mjs.map` has `virtual:#nitro/virtual/*` sources (8 in v3-cli node-server).
- **`sourcemapMinify: false`.** rolldown and Vite 8: `sourcesContent` present, no empty `mappings`. Vite 7: `sourcesContent` absent in both `-full` variants. At `build:config` the bundler config has `sourcemapExcludeSources: true`, also with `rollupConfig.output.sourcemapExcludeSources: false`. Vite 7 still has 1 empty map (`_libs/crossws.mjs.map`, `sources: []`).
- **Ignore lists.** rolldown (CLI and Vite 8) writes `ignoreList` (not `x_google_ignoreList`) in `_libs/*` and `index.mjs` maps (Vite 8 also `renderer-template`, `app`), with and without `sourcemapMinify: false`. Vite 7 (rollup) has `x_google_ignoreList` only in the 2 `-full` variants (6 maps each). v2 has `x_google_ignoreList` in `nitro.mjs.map` (node-server) and in `nitro.mjs.map` + `_/boom.mjs.map` (cloudflare-module).
- **`"hidden"`.** Maps written, 0 `sourceMappingURL` comments (v3 rolldown and v2 rollup).
- **Vite root `build.sourcemap: true` only.** 0 server maps, 1 client map in `.output/public/assets/`. No other variant has a map in `public/` or `static/`.
- **Plugin mode double bundling.** `node_modules/.nitro/vite/services/ssr/index.js.map` has `sourcesContent` and sources `../../../../../src/*.ts`. The final `_ssr/ssr.mjs.map` has sources `../../../src/ssr-boom.ts`, `../../../src/entry-server.ts` (the original files, not the services dir).
- **`nitro build` + `nitro(` in `vite.config`.** Builder `vite`, same output layout and map facts as `vite build`.
- **Hook order** (`hook-order.jsonl`). rolldown and v2 rollup: `build:before`, `rollup:before`, `build:config`, bundler hooks, `compiled`, `close`. vite builder: `build:config` runs before Vite `configResolved`; then environments `ssr`, `client`, `vite:compile:before`, `nitro`; then `close`, then `compiled`. The "Generated nitro.json" line comes last in the vite `build.log`.
- **Line 1 of `index.mjs`.** Unminified: line 1 is `globalThis.__nitro_main__ = import.meta.url;` (44 chars, own line). With `minify: true`: `index.mjs` has 2 lines, and line 1 (11203 chars) starts with `globalThis.__nitro_main__=import.meta.url;import{...`.
- **Runtime frames.** node-server `/stack` top frame without flags is in `.output/server/_chunks/boom.mjs` (rolldown `4:8`, Vite 7 `3:9`, v2 `chunks/_/boom.mjs:3:9`). With `--enable-source-maps` it is `server/utils/boom.ts:4:9` in all `sourcemap: true` variants, and `4:13` with `minify: true`. The `/ssr-stack` frames are in `_ssr/ssr.mjs`.
- **Vercel.** Route functions (`index.func`, `stack.func`, `throw.func`) are symlinks to `./__server.func`. `.vc-config.json` has `shouldAddSourcemapSupport: true` only in `-sourcemap` variants. v3 vercel splits `_libs/h3.mjs` out of `h3+rou3+srvx`.
- **Cloudflare (v3).** `server/wrangler.json` has `no_bundle: true` and an ESModule rule. Wrangler `--outdir` files are byte-identical to `.output/server` (8 of 8, 12 of 12). `--outdir` has no `.map` files, with and without `--upload-source-maps`. The `//# debugId=` comments stay.
- **Cloudflare (v2).** No `wrangler.json` without `deployConfig`. With it, `wrangler.json` has no `no_bundle` and `compatibility_flags: ["no_nodejs_compat_v2"]`. Wrangler bundles again into one `index.js` + `index.js.map`. That map chains to the original `.ts` sources (7 of 7 resolve, `sourcesContent` 7 of 7). The 6 `//# debugId=` comments of the input are gone (0 in `index.js`).
- **Native debug IDs.** `sourcemapDebugIds: true` gives a `//# debugId=` comment in each JS file and `debugId` in each map, with rolldown (also with `minify: true`) and v2 rollup. There is no runtime snippet.
- **v2 other.** `index.mjs.map` and `chunks/nitro/nitro.mjs.map` have `mappings: ""`. node-server traces `ms` into `.output/server/node_modules`. nitropack 2.14.0 reports version `2.13.6` in `nitro.json`.

### Not done

- No real deploys, so the Vercel runtime remap (`shouldAddSourcemapSupport`) and Workers frame names are not checked (ticket 22 owns Vercel).
- No source map consumer check of frames. Ticket 14 does that with these outputs.
