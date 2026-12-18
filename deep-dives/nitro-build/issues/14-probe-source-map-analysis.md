# Do the source maps in the probe outputs resolve to the original sources?

Type: research
Mode: AFK
Status: resolved
Blocked by: 04, 12, 13
Skills: research, unslop

## Question

Use the probe outputs from the two probe tickets. For each probe: does a stack frame in the final server output map back to the original source file and line (check with a source map consumer)? Do maps chain through double bundling, or do they point at intermediate files? Are `sources` paths and `sourcesContent` correct? Is any `.map` in `public/`? Are debug IDs present when the bundler can emit them? Compare the results with the code-reading claims in the source map ticket.

## Claims from research wave 1 to verify

- Server maps are off by default in v3; `sourcesContent` is removed by default; `_libs/*` chunks get `mappings: ""` (`sourcemapMinify`). Research 04, 05.
- `nitro:server-main` shifts line 1 of `index.mjs` (about 45 columns). Research 01, 04.
- `nitro:service-sourcemap` chains the `ssr` maps into the final map in plugin mode. Does a debug ID snippet from the `ssr` build survive the second bundle? Research 02, 03, 07.
- Nitro v2 does not read input maps: SolidStart 1 and Nuxt 4 (Nitro 2) maps can stop at intermediate code. Research 09, 11.
- Server function IDs with a query (`?tss-serverfn-split`, `?tsr-directive-use-server=`): does the query reach `sources`? Research 11.
- v2 `cloudflare-module` + wrangler bundles again: do maps and debug IDs still match the deployed file? Research 06.
- Native `sourcemapDebugIds`: does the `//# debugId=` comment survive minify? Research 07.

## Answer

Done with `@jridgewell/trace-mapping` on all probe outputs (scripts in `~/Documents/DEV/nitro-probes/_sourcemap-check/`), plus one new variant for `ssr` debug IDs (`variants/v3-vite8-debugids/`). Findings: [research/14-probe-source-map-analysis.md](../research/14-probe-source-map-analysis.md).

- With server maps on, the throw maps to the original file and line in every v3 and v2 variant (all builders, presets, minify, `"hidden"`), in Nuxt 4 (Nitro 2 and 3), Nuxt 5 and TanStack Start. Plugin-mode double bundling chains to `src/`.
- Fails: SolidStart 1 (maps stop at `.vinxi/build`), SolidStart 2 (`_ssr/ssr.mjs` unmapped, route chunk one line off; its service maps are correct).
- Claims: defaults confirmed; line-1 shift refuted; v2 does not read input maps, but Nuxt 4 joins them itself (partly); query ids reach `sources` (confirmed); v2 wrangler map chains, debug IDs are lost; native debug ID comments survive minify.
- New: an `ssr` service debug ID comment is lost in the second bundle, but a Sentry snippet survives with the stale ID. Client maps in `public/` hold server function source. Rolldown debug IDs come from the file content.
