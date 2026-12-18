---
label: wayfinder:map
title: Nitro build side
---

# Map: Nitro build side

## Destination

A local reference on how Nitro builds (v3 first, v2 deltas; CLI, plugin and embedded mode; standalone and inside Nuxt, SolidStart and TanStack Start), with a focus on source maps, plus a ranked list of SDK implications that are sharp enough to become GitHub issues. Fixing them is out of scope.

## Notes

- **Tracker rules:** `AGENTS.md` at the repo root. Terms: `CONTEXT.md`.
- **Lens.** Neutral facts. Each finding has evidence (file and line, or URL) and one `Sentry relevance:` line.
- **Versions.** Nitro 3.0.261211-rc (main focus), nitropack 2.14.0 (deltas only), Nuxt 4.7.1, Nuxt 5.0.0-alpha.0, SolidStart 1.5.1 and 2.2.5, TanStack Start 1.170.1, Vite 8.4.4. Use the default bundler of each stack. Note rollup vs rolldown only where it changes source maps or hooks.
- **Presets.** `node-server`, `vercel`, `cloudflare-module`.
- **Hard requirement for each source map flow (user, 2026-12-18).** The SDK must still delete the source maps that it turned on. No flow may leak source maps.
- **Scope edges.** Build-side, including everything the build decides that shows at runtime (init injection, bundled vs external deps). Client maps only where Nitro or a host changes them. Dev mode and prerender get a light pass.
- **Sources and probes** live outside the repo, because a probe inside the monorepo resolves the root `node_modules`:
  - `~/Documents/DEV/nitro-probes/_sources/npm/`: published packages (unpacked `npm pack`).
  - `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3` (`nitrojs/nitro` main) and `nitro-v2` (`nitrojs/nitro-v2`; v2 moved to its own repo).
  - `~/Documents/DEV/nitro-probes/<probe>/`: probe apps, pnpm, pinned versions, a `README.md` each.
- **Research output** goes to `research/NN-slug.md`, not to a branch.

## Decisions so far

<!-- one line per closed ticket: [title](issues/NN-slug.md): gist -->

- [How does Nitro v3 turn a config into .output?](issues/01-nitro-v3-build-pipeline.md): build = create, prepare, assets, prerender, bundle. Builder = option, else `vite` if `vite.config` contains `nitro(`, else `rolldown`. Server `sourcemap` defaults to `false`; chunk names have no hashes.
- [What differs between CLI mode, plugin mode and embedded mode in Nitro v3?](issues/02-integration-modes.md): config owner and builder are two separate choices. Vite plugins reach server code only with the `vite` builder; `buildPlugins` is the one slot every builder honors. `close`/`compiled` order differs per builder.
- [How does plugin mode use the Vite Environment API?](issues/03-vite-environment-api.md): environments `client`, `ssr` (per service), `nitro`; `nitro` builds last and bundles `ssr` again. `sharedConfigBuild` is forced, so one plugin instance serves all environments. Top-level `build.sourcemap` reaches `client` only.
- [What source map output does Nitro v3 produce, by default and per option?](issues/04-source-map-output.md): server maps off by default, `sourcesContent` removed by default, library chunks get empty mappings. Server maps never go to `public/`. With Vite 7, `sourcemapExcludeSources` is forced.
- [How does Nitro decide what to bundle and what to trace into node_modules?](issues/05-externals-and-tracing.md): v3 bundles almost every dependency (incl. `@sentry/node`, OTel, patched libs) into `_libs/*`; v2 externalizes and traces every package. Dev and prerender keep deps external.
- [What do the node-server, vercel and cloudflare-module presets do after bundling?](issues/06-preset-post-bundle-steps.md): no preset rewrites server JS or maps; they add, copy or delete files in `compiled`. Risks: wrangler bundles again (v2 default), vercel copies `__server.func` and may remap stacks at runtime.
- [Where can a build tool inject debug IDs and upload source maps in each mode?](issues/07-debug-id-and-upload-points.md): inject inside the bundler run that writes `.output/server`; upload in a Nitro `compiled` hook. `closeBundle` never runs in CLI mode. Native `sourcemapDebugIds` passes through but gives no runtime registry.
- [How can a build make Sentry init load first on the server, per mode and preset?](issues/08-server-init-injection.md): earliest in-bundle slot is `polyfills`; runtime plugins run late. Only `--import` (node-server) or an entry wrapper with a deferred `import()` reliably runs before dependencies.
- [What changes on the build side in Nitro v2 compared with v3?](issues/09-nitro-v2-deltas.md): v2 is rollup only, one config hook (`rollup:before`), `sourceMap` default on (`'hidden'` valid), deps external. v3 ignores the v2 `sourceMap` key.
- [How do Nuxt 4 and Nuxt 5 alpha hand their build to Nitro?](issues/10-nuxt-handoff.md): Nuxt 4 = embedded (Nitro bundles Vite SSR output again); Nuxt 5 alpha = plugin mode. The Nuxt major does not fix the Nitro major. With Nitro 3, `sourcemap.server: 'hidden'` becomes `true`.
- [How do SolidStart v1, SolidStart v2 and TanStack Start hand their build to Nitro?](issues/11-solidstart-tanstack-handoff.md): SolidStart 1 = embedded via vinxi (server builds minified, no maps, chain stops). SolidStart 2 and TanStack Start: Nitro optional; with `nitro/vite`, plugin mode. Nitro rc joins service maps itself.
- [Build standalone Nitro probe apps and save their outputs](issues/12-standalone-probes.md): 30 variants (v3 CLI, Vite 8, Vite 7, v2) and 12 wrangler dry runs in `~/Documents/DEV/nitro-probes/`; summary in `STANDALONE-PROBES-SUMMARY.md`. Probes show: Vite 7 has no `sourcesContent` even with `sourcemapMinify: false`; v2 wrangler re-bundle drops `//# debugId=`; v3 `no_bundle` ships files unchanged.
- [Build host framework probe apps and save their outputs](issues/13-host-framework-probes.md): 6 probes, 14 variants (Nuxt 4 + Nitro 2, Nuxt 4 + Nitro 3, Nuxt 5, SolidStart 1 and 2, TanStack Start) in `~/Documents/DEV/nitro-probes/`; summary in `HOST-PROBES-SUMMARY.md`. Probes show: Nuxt maps reach `app/` and `server/`; SolidStart 1 maps stop at `.vinxi/build`; SolidStart 2 `_ssr/ssr.mjs.map` loses `src/` files; Nitro 3 keeps `sourceMappingURL` with `'hidden'`.
- [Do the source maps in the probe outputs resolve to the original sources?](issues/14-probe-source-map-analysis.md): with server maps on, frames map to the original file and line in v3, v2, Nuxt 4/5 and TanStack Start. SolidStart 1 stops at `.vinxi/build`; SolidStart 2 final maps are broken. No line-1 shift. Wrangler re-bundle (v2) drops every `//# debugId=`. Query IDs reach `sources`.
- [What does prerendering add to the build?](issues/16-prerender.md): a second Nitro bundle (`nitro-prerender`, always Node, rolldown, no Vite plugins) runs app code and Sentry init at build time. Maps stay in `node_modules/.nitro/prerender`; only HTML reaches `.output`. `build:before`/`build:config`/`compiled` fire twice, `close` once.
- [In what order does code run in the built server output?](issues/21-execution-order.md): v3 runs bundled `_libs` and externals before the `polyfills` init. Only `--import` or a dynamic entry wrapper (`await import()`) runs init before all dependency code. `strictExecutionOrder` does not fix it.
- [Which Nuxt module hooks reach the final server output in Nuxt 5 alpha?](issues/23-nuxt5-hook-reach.md): inject via `nitro.rollupConfig.plugins` (`writeBundle`) in all variants; `addVitePlugin` never reaches the `nitro` environment. Upload in Nuxt `close` (final everywhere). Nitro `close` runs twice in Nuxt 5 + Nitro 3.
- [How does dev mode load server code and source maps in Nitro v3?](issues/15-dev-mode.md): dev server code runs in a worker thread. Plugin mode maps stacks through Vite; CLI mode shows bundle frames under `node_modules/.nitro/dev` (not in-app) unless Node runs with `--enable-source-maps`. Plugin-mode dev writes no bundle, so no write hooks fire.
- [Does the Vercel runtime change stack traces or init options for Nitro output?](issues/22-vercel-runtime-remap.md): yes. With `sourcemap` on, the launcher adds `--enable-source-maps`, so `Error.stack` already holds original frames (paths like `/server/utils/thrower.ts`). `NODE_OPTIONS=--import` and the dynamic entry wrapper both work and run init before all dependency code.
- [Why do SolidStart 2 final server maps lose the original sources?](issues/24-solidstart2-map-chain.md): `vite-plugin-solid` runs Babel again on the `ssr` output in the `nitro` environment and reads its maps from disk, so the service map applies twice. User workaround: `solid.babel.inputSourceMap: false` or exclude `vite/services/`.
- [Does a dynamic entry wrapper work on cloudflare-module?](issues/25-wrapper-on-workerd.md): yes, on local workerd (CLI, Vite 8, minified). Init runs before all bundled libs. The wrapper must re-export named exports (`$DurableObject`), and nothing async but local `import()` may run before it.
- [Where does our current build-side code disagree with the findings?](issues/17-sdk-audit.md): 38 merged candidates (from 48 part items) in 7 themes, 8 with a high severity hint. Main causes: debug IDs from an intermediate build, per-SDK source map settings that do not take effect, steps that also run in the prerender build, and late init. Not ranked yet.
- [Which SDK implications matter most?](issues/18-rank-implications.md): 34 entries in tiers P0 to P3 (4 merged, none dropped), ranked by harm, then reach, then silence. P0: init in the prerender build, service debug IDs, SolidStart 2 stale debug ID, Nitro 2 Wrangler re-bundle, `--import` init without `node_modules`.
- [Write the Nitro build-side reference](issues/19-write-reference.md): [nitro-build-reference.md](nitro-build-reference.md), 625 lines in 11 sections: build pipeline, integration modes, Vite environments, source maps and debug IDs, init order, presets, host handoffs, dev and prerender, ranked implications, open questions, and the places where research files disagree (later files win).

## Not yet specified

- **Monorepo and pnpm layouts.** Symlinked workspace packages can change nft tracing and `sources` paths. Revisit after the probe analysis.
- **User overrides.** `rollupConfig`, `rolldownConfig`, `vite.build`, `build:config` hooks that users set and that can undo what a Sentry plugin configures.
- **Build determinism and release names.** v3 chunk names have no hashes, and rolldown debug IDs come from file content, so identical files share one ID across builds and projects. Does that matter for release or debug ID matching?
- **Dev mode in host frameworks.** Nuxt 4 + Nitro 3 and Nuxt 5 dev (`node_modules/.nitro/dev` or the Vite runner?), and `cloudflare-module` dev with the miniflare runner.
- **Static generation.** `nuxt generate`, and whether SolidStart 2 and TanStack Start use Nitro's prerenderer. Do hook order and the double module run change?

## Out of scope

- The architecture decision (where shared build-side Sentry logic for Nitro-based frameworks lives). A follow-up effort.
- Fixes to the SDK implications found.
- Presets other than `node-server`, `vercel`, `cloudflare-module`.
- Runtime instrumentation behavior after init.
- Nitro-less server variants (`@nuxt/vite-server`, Start without Nitro). Not Nitro; the Nuxt vite-server effort covers the Nuxt case.
- Builders and plugin hosts that no stack in scope uses by default: `rspack`, `bun`, `builder: false`, the experimental Rsbuild plugin (`nitro/rsbuild`). User decision after research wave 1.
