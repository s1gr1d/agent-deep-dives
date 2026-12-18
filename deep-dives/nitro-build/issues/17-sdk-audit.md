# Where does our current build-side code disagree with the findings?

Type: research
Mode: AFK
Status: resolved
Blocked by: 01, 02, 03, 04, 05, 06, 07, 08, 09, 10, 11, 14, 15, 16, 21, 22, 23, 24, 25
Skills: research, unslop

## Question

Compare the build-side code of `@sentry/nitro`, `@sentry/nuxt`, `@sentry/solidstart`, `@sentry/tanstackstart-react` and the Vite/rollup parts of `@sentry/bundler-plugins` with all findings on the map. Check the repo on `origin/develop`. Output a list of candidate SDK implications (see `CONTEXT.md`): each with the evidence, the affected mode/version/preset, and the user impact.

## Leads from research wave 1

- `packages/nuxt` sets `sourceMap = 'hidden'` (v2 key). Nitro v3 reads `sourcemap` and ignores it. Research 04, 09, 10.
- Plugin mode: a top-level Vite `build.sourcemap` reaches `client` only. Plugin state is shared across environments; `writeBundle`/`closeBundle` run once per environment; `closeBundle` never runs in CLI mode. Research 03, 07.
- Sentry's TanStack plugin joins service maps; Nitro rc now does this too (`nitro:service-sourcemap`). Research 04, 11.
- v3 bundles `@sentry/node`, OTel and the patched libraries into `_libs/*`: runtime patching cannot reach them. Two copies of `@sentry/node` are possible. Are `_libs/` frames marked `in_app`? Research 05.
- Init: `polyfills` is the earliest in-bundle slot; runtime plugins run late. Research 08.
- The vercel preset copies `__server.func` in `compiled`: debug IDs or map deletion after that miss the copies. Research 06, 07.

## Leads from research wave 2

- A debug ID injected in the `ssr` build reaches the final chunk only as a stale snippet. Keep injection out of Vite service environments. Research 14.
- Rolldown native debug IDs come from content: identical files share an ID across builds and projects. Research 14.
- Public client maps contain server function source in `sourcesContent`. Research 14.
- The `polyfills` init runs after bundled libs and externals (v3). `--import` plus a bundled SDK can give two `@sentry/node` copies. Research 21.
- Nuxt: `addVitePlugin` never reaches the `nitro` environment; `nitro.rollupConfig.plugins` does. Does the vercel `.func` copy exist at Nuxt `close`? Research 23.
- Prerender runs Sentry init at build time in a `nitro-prerender` worker; check that the SDK guards cover v3 and Nuxt 4 embedded. Research 16.

## Leads from research wave 3

- Vercel with `sourcemap` on: frames arrive already mapped (`--enable-source-maps`). Does debug ID lookup still match, and what does Sentry processing do with pre-mapped frames? Research 22.
- Dev: CLI-mode frames under `node_modules/.nitro/dev` are not in-app; Nitro never enables Node source maps. Would `process.setSourceMapsEnabled(true)` help? Research 15.
- SolidStart 2: an SDK plugin in the `nitro` environment can strip `//# sourceMappingURL=` from service files (`order: 'pre'`). Does any Sentry Vite plugin transform `.js` in all environments? Research 24.
- Entry wrapper: works on Node, Vercel and workerd, but must re-export every named export of the user entry. Research 21, 22, 25.

## Answer

The SDK build-side code disagrees with the findings in 38 merged candidates (from 48 part items): debug IDs 5, source map settings and chain 12, upload timing and hooks 5, server init order 5, dependency bundling and instrumentation 4, prerender and dev 3, docs 4. Eight candidates have a high severity hint. The list is not ranked. Ticket 18 ranks it.

- Merged list, cross-cutting patterns, open checks: [17-sdk-audit](../research/17-sdk-audit.md)
- Parts: [17a](../research/17a-audit-nitro-bundler-plugins.md) (`@sentry/nitro`, `@sentry/bundler-plugins`, `sentryNitro()`), [17b](../research/17b-audit-nuxt.md) (`@sentry/nuxt`), [17c](../research/17c-audit-solidstart-tanstack.md) (`@sentry/solidstart`, `@sentry/tanstackstart-react`)
