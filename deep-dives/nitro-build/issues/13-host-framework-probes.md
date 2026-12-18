# Build host framework probe apps and save their outputs

Type: task
Mode: AFK
Status: resolved
Blocked by: None
Skills: unslop

## Question

Build one probe per host framework in `~/Documents/DEV/nitro-probes/` (pnpm, pinned versions, `README.md` per probe): Nuxt 4.7.1, Nuxt 5.0.0-alpha.0, SolidStart 1.5.1, SolidStart 2.2.5, TanStack Start 1.170.1 with the Nitro Vite plugin. Use the `node-server` preset, enable server source maps, add one server route or server function that throws. Keep each build output and record its layout.

## Added after research wave 1

- Nuxt 4.7.1 twice: with its default Nitro (nitropack 2) and with `nitro` v3 installed (Nuxt 4.7.1 then runs Nitro 3).
- SolidStart 2.2.5 and TanStack Start: use `nitro/vite` (plugin mode), because both can also run without Nitro.
- Keep the intermediate SSR output (`.nuxt/dist/server`, `.vinxi`, Vite `ssr` environment output) next to the final `.output`, so the analysis can compare both bundling steps.

## Answer

Six probes are built, with no Sentry SDK, `node-server` preset, one throwing server route, one throwing server function or SSR page, and source maps on in at least one variant. Each probe has a `README.md` (pinned versions, commands, layout facts) and a `probe.sh` that builds every variant again. pnpm 12.21.0, Node.js 24.22.3, one shared pnpm store.

Overview of all variants: `~/Documents/DEV/nitro-probes/HOST-PROBES-SUMMARY.md` (map counts, `sourceMappingURL`, `sourcesContent`, empty `mappings`, query `sources`, public maps, project stack frames raw and with `node --enable-source-maps`). Tools: `~/Documents/DEV/nitro-probes/_tools/` (`capture.mjs`, `log-bundlers.mjs`, `run-throw.sh`, `summarize-host.mjs`, `README.md`).

Each variant is in `<probe>/outputs/<variant>/`: the final `.output` (`output/`), the intermediate SSR output, `facts.md` / `facts.json` (per file: `sourceMappingURL`, debug ID; per map: `sources` sample, query `sources`, `sourcesContent`, `mappings` length), `build.log`, `loaded.log` (bundler versions that the build loaded), `runtime.log`, `runtime-enable-source-maps.log`.

| Probe (`~/Documents/DEV/nitro-probes/`) | Variants | Intermediate SSR output captured | Bundlers that ran (from `loaded.log`) |
| --- | --- | --- | --- |
| `nuxt4-nitro2` | `server-true`, `server-hidden` | `.nuxt/dist/server`, `.nuxt/dist/client` | nitropack 2.14.0 + rollup 4.71.1; Vite 8.4.4 + rolldown 1.5.0 |
| `nuxt4-nitro3` | `server-true`, `server-hidden` | `.nuxt/dist/server`, `.nuxt/dist/client` | nitro 3.0.261211-rc + rolldown 1.3.4; Vite 8.4.4 + rolldown 1.5.0 |
| `nuxt5` | `server-true`, `server-hidden` | `.nuxt/vite/services/ssr` | Vite 8.4.4 + rolldown 1.5.0 (`nitro` env); nitro rc also loads rolldown 1.3.4 |
| `solidstart1` | `vite-default`, `vite-sourcemap` | `.vinxi/build` | vinxi 0.5.11, Vite 6.4.6 + rollup 4.71.1 (3 child processes); nitropack 2.14.0 + rollup 4.71.1 |
| `solidstart2` | `nitro-default`, `nitro-sourcemap`, `vite-sourcemap` | `node_modules/.nitro/vite/services/ssr` | Vite 8.4.4 + rolldown 1.5.0, nitro 3.0.261211-rc |
| `tanstack-start` | `nitro-default`, `nitro-sourcemap`, `vite-sourcemap` | `node_modules/.nitro/vite/services/ssr` | Vite 8.4.4 + rolldown 1.5.0, nitro 3.0.261211-rc |

Facts that later tickets need (details and evidence in each probe `README.md` and `facts.md`):

- nitropack 2.14.0 writes `"nitro": "2.13.6"` to `.output/nitro.json` (`nitropack/dist/meta/index.mjs` has that string). Nuxt prints "Nitro 2.14.0".
- Nuxt 4.7.1 + `nitro` 3 runs two rolldown versions in one build: 1.3.4 for Nitro (from `@nuxt/nitro-v3-server`), 1.5.0 for Vite.
- Nuxt 5 alpha has no `.nuxt/dist`. The client writes straight to `.output/public`. The SSR service writes to `.nuxt/vite/services/ssr/` with two entries, `index.mjs` (Nitro service entry) and `server.mjs` (Nuxt app). 7 of 20 service JS files have no `.map`. SolidStart 2 and TanStack Start write no `dist/`; their `ssr` output goes to `node_modules/.nitro/vite/services/ssr/`. Questions in research 10 (F7) and 11 (D1).
- `sourcemap.server: 'hidden'`: with nitropack 2 no JS file has a `sourceMappingURL` comment. With Nitro 3 (Nuxt 4 + `nitro`, Nuxt 5) every final JS file with a map keeps the comment. Research 10 (F6).
- No final server map has `sourcesContent`. Intermediate Vite SSR maps have it (Nuxt, SolidStart 1 with Vite maps on, SolidStart 2, TanStack Start).
- Final maps with `mappings: ""`: Nuxt 4 + Nitro 2: 9 of 16; Nuxt 4 + Nitro 3: 13 of 26; Nuxt 5: 16 of 28; SolidStart 2: 5 of 9; TanStack Start: 8 of 13. In SolidStart 2, the service map `index.js.map` lists `src/lib/boom.ts`, `src/app.tsx`, `src/entry-server.tsx`, but the final `_ssr/ssr.mjs.map` lists only `node_modules` files and has empty `mappings`. The server function frames then stay in `.output/server/_ssr/ssr.mjs` with `--enable-source-maps`.
- Query strings in `sources`: SolidStart 1 intermediate maps (`?tsr-directive-use-server=`, `?pick=GET`, `?pick=default&pick=$css`); SolidStart 2 service and final maps (`?pick=GET&lang.ts`, `?pick=default&pick=$css&lang.tsx`); TanStack Start service and final maps (`?tss-serverfn-split`, `?tsr-split=component`).
- SolidStart 1: vinxi server routers are minified and have no maps by default. With `vite.build.sourcemap: true` the `.vinxi/build` maps exist, but the final `.output/server` maps are the same in both variants: each lists only the `.vinxi/build/...` file it came from. `--enable-source-maps` frames point to `.vinxi/build/.../*.js:1:<col>`. Research 11 (A4, A5).
- SolidStart 2 and TanStack Start: top-level Vite `build.sourcemap: true` gives client maps only, no server maps. Nitro `sourcemap: true` gives service and final server maps. Research 11 (D1).
- Nuxt (all three) maps chain to `server/api/boom.ts` and `app/pages/index.vue` through double bundling, with Nitro 2 (rollup) and Nitro 3 (rolldown).
- Client maps are in `.output/public` for Nuxt (5, `client: true`), SolidStart 1 and 2 (3, only with Vite maps on), TanStack Start (2, only with Vite maps on). No server map is in `public/`.
- No build emits a `//# debugId=` comment or a `debugId` map field (no variant asks for one).
- Runtime: server function errors in SolidStart 1 and 2 and in TanStack Start go back in the response body (seroval). SolidStart 1 includes the `.output` stack. TanStack Start prints nothing on the server for server function and loader errors. TanStack Start server functions need `Sec-Fetch-Site`, `Origin` or `Referer`, else 403.
