# 17c: Audit of the build side of `@sentry/solidstart` and `@sentry/tanstackstart-react`

Ticket: [17-sdk-audit](../issues/17-sdk-audit.md), part C. Part A (`@sentry/nitro`, `@sentry/bundler-plugins`, `@sentry/server-runtime-injection`) is in [17a](17a-audit-nitro-bundler-plugins.md). Part B (`@sentry/nuxt`) is in [17b](17b-audit-nuxt.md).

## Scope and method

- Repo: `$REPO` = `/Users/sigridh/.t3/worktrees/sentry-javascript/1362bcd0-a6e90d4864f0cb39`. All SDK line numbers are on `origin/develop` (`94d01692f1`, 2026-12-17). The worktree `HEAD` has the same build code in `packages/solidstart/src`, `packages/tanstackstart-react`, `packages/nitro` and `packages/bundler-plugins`. Only three SolidStart test files are different.
- In scope:
  - `packages/solidstart`, SolidStart 1 (vinxi + nitropack 2): `withSentry`, `sentrySolidStartVite`, `config/*`, `vite/sourceMaps.ts` (`makeAddSentryVitePlugin`).
  - `packages/solidstart`, SolidStart 2 (Vite + `nitro/vite`): `sentrySolidStart`, `vite/sourceMaps.ts` (`makeAddSentryVitePluginSolidStart2`, `makeEnableSourceMapsVitePlugin`).
  - `packages/tanstackstart-react/src/vite/*`, with and without the Nitro Vite plugin.
  - Topics: Vite plugins, source map settings, the join of Nitro service maps, debug ID injection and upload, server init injection, environment handling.
- I note the calls into `@sentry/nitro` and `@sentry/bundler-plugins`. Part A audits that code.
- Probes. I made four new folders in `~/Documents/DEV/nitro-probes/` (`$P` below). I did not change the existing probes. Each folder has a `README.md` with the variants and the commands.
  - `$P/ss2-sentry/`: copy of `ss2-mapchain` with `@sentry/solidstart`. Variants: `nitro-hidden` (no Sentry), `sentry-default`, `sentry-keep` (`sourcemaps.delete: false`), `sentry-user-true` (`nitro({ sourcemap: true })`), `sentry-delete-true`, `sentry-nitroconfig-false` (`sourcemap: false` in `nitro.config.ts`). A capture plugin copies `.output/server` and the service dir in the last `writeBundle` of the `nitro` environment, before `@sentry/nitro` runs in `compiled`.
  - `$P/ss2-sentry-nitro261103/`: the same app on `nitro@3.0.261103-rc`, variant `sentry-keep`.
  - `$P/tanstack-sentry/`: TanStack Start with `nitro/vite`. Variants: `sentry-default`, `sentry-keep`, `sentry-user-true`, `sentry-no-compose` (the SDK compose plugin removed).
  - `$P/ss1-sentry/`: SolidStart 1 with `withSentry`. Variants: `sentry-default`, `sentry-keep`.
  - All probes use a fake auth token and `sentryUrl: http://127.0.0.1:9/`, so every upload fails. The plugin `errorHandler` logs the staged files. I read the staged dirs before the plugin removed them.
  - Runtime debug ID check: `scratchpad/dbid/check.mjs` loads each final chunk's snippet and calls `getFilenameToDebugIdMap` from `@sentry/core`.
- Versions: `@sentry/solidstart@11.27.0` and `@sentry/tanstackstart-react@11.27.0` from npm. The build code of 11.27.0 and `origin/develop` has no difference that matters here (only tunnel and auto-instrument warnings change). `nitro@3.0.261211-rc` and `3.0.261103-rc`, `@solidjs/start@2.2.5`, `@solidjs/start@1.5.1` + `vinxi@0.5.11` + `nitropack@2.14.0`, `@tanstack/react-start@1.170.1`, `vite@8.4.4`, preset `node-server`.

## Summary

I found 17 candidate SDK implications. The worst are in SolidStart. Its server stack traces do not resolve correctly in the default setup:

- SolidStart 2: the Sentry Vite plugin also runs in the Nitro `ssr` service environment. The final server chunks keep the debug IDs of the service files (C1).
- SolidStart 2: `@sentry/nitro` then injects a second debug ID. At runtime the old one wins, and no uploaded file matches it exactly (C2).
- SolidStart 1: the SDK injects and uploads at the vinxi router step. Nitro 2 bundles again, keeps the router debug IDs, and the SDK never uploads the final maps (C3).

TanStack Start already has the fixes that SolidStart 2 needs (service exclusion, user `sourcemap` lookup, service map join for older Nitro). Most TanStack items are risks, not bugs.

| ID | Title | Type | Confidence |
| --- | --- | --- | --- |
| C1 | SolidStart 2: final server chunks get the debug IDs of the Nitro `ssr` service build | bug | probe-verified |
| C2 | SolidStart 2: `@sentry/nitro` injects a second debug ID, and the old one wins at runtime | bug | probe-verified |
| C3 | SolidStart 1: server debug IDs and uploads belong to `.vinxi/build`, not to the final Nitro output | bug | probe-verified |
| C4 | SolidStart 2: the SDK ignores `sourcemap` in `nitro({...})` and `nitro.config.ts` | bug | probe-verified |
| C5 | SolidStart 2: `sourcemaps.delete: true` removes the service maps before Nitro joins them | bug | probe-verified |
| C6 | SolidStart 2: no service map join on Nitro older than `3.0.261211-rc` | gap | probe-verified |
| C7 | SolidStart 2: `sourcemap: true` gives double-mapped server maps (vite-plugin-solid) | risk | probe-verified |
| C8 | TanStack Start: move the Nitro service map join into a shared place | opportunity | probe-verified |
| C9 | TanStack Start: the user `sourcemap` lookup reads the internal `nitro.options._c12` | risk | code-read |
| C10 | TanStack Start: the upload scans traced `.output/server/node_modules` | risk | probe-verified |
| C11 | TanStack Start: the server output has two copies of `@sentry/core` | risk | probe-verified |
| C12 | SolidStart 2, TanStack Start: `Sentry.init` runs after bundled libraries and externals | risk | code-read + research |
| C13 | TanStack Start: the Nitro prerender build runs the server instrumentation plugin | risk | code-read |
| C14 | SolidStart 2, TanStack Start: on Vercel, a user `sourcemap: true` gives pre-mapped frames | risk | code-read + research |
| C15 | TanStack Start, SolidStart 1: `sourcemaps.delete: false` publishes client maps with server function source | docs / risk | probe-verified |
| C16 | SolidStart 2: JSDoc of `makeAddSentryVitePluginSolidStart2` describes the wrong scope | docs | probe-verified |
| C17 | SolidStart 2: no server setup without `nitro/vite` | gap / docs | code-read |

## Candidate SDK implications

### C1. SolidStart 2: final server chunks get the debug IDs of the Nitro `ssr` service build

- Type: bug.
- Affected: `@sentry/solidstart`, SolidStart 2, with `nitro/vite`. Vite 8. All presets. Default options (source maps on).
- Evidence:
  - `makeAddSentryVitePluginSolidStart2` scopes the bundler plugin by `consumer` only. Every non-client environment gets it, also the Nitro `ssr` service: `packages/solidstart/src/vite/sourceMaps.ts:186-193`. Without a runtime release it is not scoped at all: `:183`.
  - TanStack Start excludes the service with `applyToEnvironment: !isNitroService(env)`: `packages/tanstackstart-react/src/vite/sourceMaps.ts:143`, `nitroSourceMaps.ts:37-43`.
  - The bundler plugin does not inject when a chunk already has a snippet (`hasExistingDebugID`, `packages/bundler-plugins/src/rollup/index.ts:171-223`). The `nitro` environment bundles the service files, so the final chunk keeps the service snippet.
  - Conflicts with research 07 (debug ID must be injected in the last build step that changes the file) and research 02 / 14 (the service output is an intermediate build).
  - Probe `$P/ss2-sentry/` (`sentry-default`, `sentry-keep`): `_ssr/ssr.mjs` has debug ID `01bbef70`, which is the ID of `node_modules/.nitro/vite/services/ssr/index.js`. `_ssr/boom-*.mjs` has `2ae05fea`, also a service ID. The plugin uploads three times (client, service dir, `.output/server`). The service upload and the `nitro` upload both contain `01bbef70` and `2ae05fea`, for two different files with two different maps.
  - Same root cause as part A, A2 (`sentryVitePlugin` of `@sentry/node/vite`).
- User impact: Sentry gets two artifacts for one debug ID. If it picks the service map, it resolves a final-chunk position against the wrong file. Server stack traces of SolidStart 2 apps can show wrong source lines.
- Fix direction: reuse `isNitroService` from TanStack Start (or move it to a shared package) and exclude the service environments.
- Confidence: probe-verified (build output and staged uploads). How Sentry picks between two artifacts with the same ID is not verified (see part A, "Not checked").

### C2. SolidStart 2: `@sentry/nitro` injects a second debug ID, and the old one wins at runtime

- Type: bug.
- Affected: `@sentry/solidstart`, SolidStart 2, with `nitro/vite`. All presets. Default options.
- Evidence:
  - The SolidStart 2 plugin adds the Vite bundler plugin, which injects and uploads in the `nitro` environment (C1). It also adds `@sentry/nitro` through `setupSentryNitroModule`: `packages/solidstart/src/vite/sentrySolidStart.ts:160-166`.
  - `@sentry/nitro` injects again in `compiled` and uploads `.output/server` again: `packages/nitro/src/sourceMaps.ts:20`, `:67`, `:72`.
  - Probe `$P/ss2-sentry/`: after `compiled`, each final chunk has two snippets. Example: `_ssr/ssr.mjs` has `8f13bbc3` (new, on line 1, plus a `//# debugId` comment) and `01bbef70` (from the service). The new snippet adds one line. The throw is at line 11752 in the final file and at 11751 in the file that the Vite plugin uploaded.
  - Runtime check (`check.mjs` with `getFilenameToDebugIdMap` of `@sentry/core`): `_ssr/ssr.mjs -> 01bbef70`, `_ssr/boom-*.mjs -> 2ae05fea`. The last snippet to run wins, and that is the old one (`packages/core/src/utils/debug-ids.ts`).
  - Result: the event carries `01bbef70`. The artifacts with that ID are the service file (wrong file) or the `nitro`-env file (one line off). The correct artifact (`8f13bbc3`, uploaded by `@sentry/nitro`) is never referenced.
  - On `vercel`, `@sentry/nitro` injects after the preset copies (part A, A3). The `.func` copies then have only the stale service snippet. Code-read.
- User impact: server frames resolve to the wrong line or the wrong file. Each build uploads the server output two times. Build time and artifact storage double.
- Fix direction: one owner for the `nitro` environment. Either the Vite plugin skips the `nitro` environment and `@sentry/nitro` does the work, or the SDK turns off the `@sentry/nitro` source map step (it already gives options to `setupSentryNitroModule`). Part A should decide if `injectDebugIds` must skip files that have a snippet.
- Confidence: probe-verified.

### C3. SolidStart 1: server debug IDs and uploads belong to `.vinxi/build`, not to the final Nitro output

- Type: bug.
- Affected: `@sentry/solidstart`, SolidStart 1 (vinxi 0.5, nitropack 2). All presets. Default options.
- Evidence:
  - `withSentry` adds the Sentry Vite plugin to each vinxi router: `packages/solidstart/src/config/withSentry.ts:63-68`, `vite/sentrySolidStartVite.ts:65-78`, `vite/sourceMaps.ts:72-131`. The routers build to `.vinxi/build`. Nitro 2 then bundles that output again.
  - The Nitro module of `withSentry` (`config/withSentry.ts:73-121`) adds banners, orchestrion and the instrument file. It does nothing for maps or debug IDs of the final output.
  - Conflicts with research 11 (A3 to A5: Nitro 2 reads no input maps, final output is the deployed code) and research 14 (claims 3 and 4).
  - Probe `$P/ss1-sentry/`: final `.output/server/chunks/build/ssr.mjs` has debug ID `dccad2a8`, the ID of `.vinxi/build/ssr/index.js`. The throw at final `174:8` maps only to `.vinxi/build/ssr/index.js:1:4376` (a one-line minified intermediate). The uploaded intermediate map cannot resolve final positions. The final maps stay in `.output/server` with `//# sourceMappingURL`. Nothing uploads or deletes them. `index.mjs.map` is empty. `boom.mjs` and `boom2.mjs` share ID `a537c517` (same content).
  - The intermediate maps themselves are correct (`src/lib/boom.ts:4:8`).
- User impact: server stack traces of SolidStart 1 apps do not resolve to source. Final maps ship in the deployed server output.
- Fix direction: in the `withSentry` Nitro module, inject debug IDs and upload `.output/server` in `compiled`, as `@sentry/nitro` does. Skip the server routers in the Vite plugin. Nitro 2 does not chain input maps, so the SDK must also chain the final map to the router maps, or set Nitro 2 to keep the router code unminified.
- Confidence: probe-verified. SolidStart 1 is in maintenance. Effort versus value is a team decision.

### C4. SolidStart 2: the SDK ignores `sourcemap` in `nitro({...})` and `nitro.config.ts`

- Type: bug.
- Affected: `@sentry/solidstart`, SolidStart 2, with `nitro/vite`. All presets.
- Evidence:
  - `makeSentryNitroPlugin` reads only the `nitro` key of the Vite config: `packages/solidstart/src/vite/sentrySolidStart.ts:160-166`. A value in `nitro({ sourcemap })` (plugin options) or in `nitro.config.ts` is not visible there.
  - Nitro merges plugin options before the Vite `nitro` key (defu, first wins), and passes the result as c12 `overrides`, which win over `nitro.config.ts` (research 03 / 01).
  - TanStack Start reads the real layers from `nitro.options._c12.layers` in a Nitro module: `packages/tanstackstart-react/src/vite/nitroSourceMaps.ts:76-85`.
  - Probe `$P/ss2-sentry/` `sentry-user-true` (`nitro({ sourcemap: true })`): `@sentry/nitro` logs "Enabled hidden source map generation". The effective value stays `true`, so files keep `//# sourceMappingURL`, the research 24 double-map bug occurs (C7), and `@sentry/nitro` deletes all maps in `.output/server`.
  - Probe `sentry-nitroconfig-false` (`sourcemap: false` in `nitro.config.ts`): the SDK value `'hidden'` overrides it. The build makes, uploads and deletes maps.
- User impact: users cannot keep or turn off server maps in the places that Nitro documents. The maps they ask for are deleted. A user `false` is ignored.
- Fix direction: decide in a Nitro module from the merged layers, as TanStack Start does (and see C9).
- Confidence: probe-verified.

### C5. SolidStart 2: `sourcemaps.delete: true` removes the service maps before Nitro joins them

- Type: bug.
- Affected: `@sentry/solidstart`, SolidStart 2, with `nitro/vite`. Option `sourcemaps.delete: true` (or a delete glob that matches the service dir).
- Evidence:
  - The bundler plugin runs in the `ssr` service environment (C1). With deletion on, it drops the service maps when that environment writes.
  - `nitro:service-sourcemap` reads the service maps later, in the `nitro` environment (research 02 F, research 24).
  - Probe `$P/ss2-sentry/` `sentry-delete-true`: the service dir has 0 maps when the `nitro` build starts. The staged final `ssr.mjs.map` has one source, `../../../node_modules/.nitro/vite/services/ssr/index.js`.
- User impact: final server maps stop at the service file. Stack traces show bundled service code, not app source.
- Fix direction: the same as C1. When the plugin skips the service environments, it does not delete their maps.
- Confidence: probe-verified.

### C6. SolidStart 2: no service map join on Nitro older than `3.0.261211-rc`

- Type: gap.
- Affected: `@sentry/solidstart`, SolidStart 2 on `nitro` 3 betas and `3.0.261103-rc` and older. These are in the `@sentry/nitro` peer range. The E2E app `solidstart-2` pins `3.0.260610-beta`.
- Evidence:
  - `nitro:service-sourcemap` exists only in `nitro@3.0.261211-rc`. It is absent in `3.0.260415-beta`, `260610-beta`, `260903-beta` and `261103-rc` (npm packs).
  - TanStack Start has its own join for these versions: `packages/tanstackstart-react/src/vite/nitroSourceMaps.ts:102-121`. SolidStart has nothing.
  - Probe `$P/ss2-sentry-nitro261103/`: final maps stop at the service file (`_ssr/ssr.mjs:11751:7 -> services/ssr/index.js:12153:7`).
- User impact: on these Nitro versions, server stack traces do not reach source. The E2E app does not catch it, because it does not assert server frames against source.
- Fix direction: see C8.
- Confidence: probe-verified.

### C7. SolidStart 2: `sourcemap: true` gives double-mapped server maps (vite-plugin-solid)

- Type: risk.
- Affected: `@sentry/solidstart`, SolidStart 2 with `nitro/vite` on `3.0.261211-rc`. Only when the Nitro `sourcemap` is `true` (a user value in the Vite `nitro` key, or any value that C4 lets through).
- Evidence:
  - Research 24: vite-plugin-solid transforms the service `.js` files again in the `nitro` environment and reads the input map through `//# sourceMappingURL`. Nitro also joins the map. The result is a map that is applied two times. Research 24 F5 proposes a plugin that strips the comment.
  - Probe `$P/ss2-sentry/` `nitro-hidden` (no Sentry, `'hidden'`): no comment, correct maps (`ssr.mjs:7475:7 -> src/lib/boom.ts:4:8`). `sentry-default` and `sentry-keep` (SDK sets `'hidden'`): correct. `sentry-user-true`: `boom.mjs` maps to `boom.ts?pick=GET&lang.ts:1:0`, and the `ssr.mjs` throw does not map.
- User impact: users who set `sourcemap: true` get wrong server frames. The SDK default avoids it.
- Fix direction: add the strip plugin of research 24 F5 to the SDK (or to the shared join of C8). Or document that `'hidden'` is required. Report upstream.
- Confidence: probe-verified.

### C8. TanStack Start: move the Nitro service map join into a shared place

- Type: opportunity.
- Affected: `@sentry/tanstackstart-react` with `nitro/vite`. Also `@sentry/solidstart` (C6) and `@sentry/nitro` users with a Vite service.
- Evidence:
  - `makeComposeNitroServiceSourceMapsPlugin` (`packages/tanstackstart-react/src/vite/nitroSourceMaps.ts:102-121`) does what `nitro:service-sourcemap` does on `3.0.261211-rc`.
  - Probe `$P/tanstack-sentry/`: `sentry-keep` and `sentry-no-compose` give the same final maps on `261211-rc` (boom -> `src/lib/boom.ts?tss-serverfn-split:4:8`, router -> `src/routes/api/boom.ts:7:14`). So the plugin is not necessary there. It is still necessary on older Nitro (C6).
- User impact: none today for TanStack Start. SolidStart 2 users on older Nitro need the same plugin.
- Fix direction: move the plugin to `@sentry/nitro` (or `server-utils`) and turn it on only when Nitro has no `nitro:service-sourcemap`. Put the research 24 strip step there too (C7). Remove it when the Nitro peer floor is `3.0.261211-rc` or higher.
- Confidence: probe-verified.

### C9. TanStack Start: the user `sourcemap` lookup reads the internal `nitro.options._c12`

- Type: risk.
- Affected: `@sentry/tanstackstart-react` with `nitro/vite`.
- Evidence: `packages/tanstackstart-react/src/vite/nitroSourceMaps.ts:29`, `:76-85`. `_c12` is not public Nitro API. If Nitro removes or renames it, `layers` is `undefined`. The plugin then returns early (`:78-84`) and does not set `'hidden'`. Unless the user sets `sourcemap`, the server build has no maps, and the SDK gives no warning.
- User impact: a silent change in server source maps after a Nitro update.
- Fix direction: warn when `_c12` is missing. Ask Nitro for a public way to read the user value, or read `nitro.options.sourcemap` before modules change it.
- Confidence: code-read.

### C10. TanStack Start: the upload scans traced `.output/server/node_modules`

- Type: risk.
- Affected: `@sentry/tanstackstart-react` with `nitro/vite`, preset `node-server` (and other presets that trace packages). Also SolidStart 2.
- Evidence:
  - nf3 keeps `@sentry/tanstackstart-react` external and traces it into `.output/server/node_modules` (research 05).
  - The Vite bundler plugin uploads from the output dir with `**/*.js` in `writeBundle` (`packages/bundler-plugins/src/rollup/index.ts:245-285`).
  - Probe `$P/tanstack-sentry/`: `.output/server/node_modules` has `@sentry/{conventions,core,node,opentelemetry,server-runtime-injection,server-utils,tanstackstart-react}` and `@opentelemetry/api`. The upload step logs 92 "Could not determine debug ID" lines for these files.
- User impact: slower builds and noisy logs. Possibly uploads of third-party files. The root cause is in the bundler plugin (part A, A17).
- Confidence: probe-verified (scan and logs). What the CLI uploads in the end is not verified, because the uploads failed on purpose.

### C11. TanStack Start: the server output has two copies of `@sentry/core`

- Type: risk.
- Affected: `@sentry/tanstackstart-react` with `nitro/vite`.
- Evidence:
  - `tunnelRoute.ts` resolves the SDK package to a file id: `packages/tanstackstart-react/src/vite/tunnelRoute.ts:198-199`. The `ssr` service then bundles that file and its imports.
  - Probe `$P/tanstack-sentry/`: `_ssr/ssr.mjs` contains `@sentry/core` (esm) and `@sentry/tanstackstart-react/build/esm/server/{releaseMetaTag,tunnelRoute}.js`. `index.mjs` imports the external `@sentry/tanstackstart-react` for the instrument file.
  - Tunnel state is in a global singleton keyed by SDK version (`packages/core/src/utils/tunnelStore.ts`), so the copies share it.
- User impact: larger server bundle. A future module-level state in the bundled code would not be shared. No functional break found.
- Fix direction: keep the resolved id external in the service build, or import from a subpath that nf3 keeps external.
- Confidence: probe-verified (bundle content). Impact is low.

### C12. SolidStart 2, TanStack Start: `Sentry.init` runs after bundled libraries and externals

- Type: risk.
- Affected: `@sentry/solidstart` (SolidStart 2) and `@sentry/tanstackstart-react`, both with Nitro runtime plugin init.
- Evidence:
  - TanStack Start adds the instrument file as the first Nitro runtime plugin: `packages/tanstackstart-react/src/vite/serverInstrumentation.ts:74-83`. SolidStart 2 uses the same model (`vite/sentrySolidStart.ts:61-63`).
  - Research 21 and 08: Nitro runtime plugins run after the `_libs` chunks and the external imports are evaluated. Only an `--import` preload or the dynamic `import()` wrapper runs first.
  - Orchestrion covers the libraries in `INSTRUMENTED_MODULE_NAMES` (`vite/sentrySolidStart.ts:63`, `tanstackstart-react/src/vite/sentryTanstackStart.ts:149`). Integrations that need OpenTelemetry module patching cannot patch modules that are already loaded.
- User impact: libraries outside the orchestrion list get no spans, with no warning. Same as part A, A14.
- Fix direction: document the orchestrion list as the supported set. Warn when the user adds an OpenTelemetry-only integration. Or offer the `--import` path.
- Confidence: code-read + research.

### C13. TanStack Start: the Nitro prerender build runs the server instrumentation plugin

- Type: risk.
- Affected: `@sentry/tanstackstart-react` with `nitro/vite` and Nitro prerender routes (`nitro.prerender`), not TanStack's own prerender.
- Evidence:
  - `serverInstrumentation.ts` returns early for `nitro.options.dev` (`:51`) and `node === false` (`:57`). It has no check for the `nitro-prerender` preset.
  - The runtime guard is only `process.env.TSS_PRERENDERING` (`packages/tanstackstart-react/src/server/sdk.ts:11`). TanStack sets that variable for its own prerender, not for the Nitro prerender instance (research 16 F3, F6, F8).
- User impact: `Sentry.init` can run during the build and send build-time events or spans to the production project. Same pattern as part A, A6.
- Fix direction: skip the plugin when `nitro.options.preset === 'nitro-prerender'`.
- Confidence: code-read. Not probed.

### C14. SolidStart 2, TanStack Start: on Vercel, a user `sourcemap: true` gives pre-mapped frames

- Type: risk.
- Affected: both SDKs with `nitro/vite`, preset `vercel`, user `sourcemap: true`. For SolidStart 2, only the Vite `nitro` key reaches the SDK (C4).
- Evidence: research 22. With `sourcemap: true`, Nitro sets `shouldAddSourcemapSupport`. Vercel then maps stack frames in the runtime before Sentry sees them. TanStack Start respects the user value (`nitroSourceMaps.ts:76-87`), so the user value reaches Nitro. Part A, A13 and part B, B1 have the same item.
- User impact: frames point to source paths, but Sentry applies the uploaded maps on top. Results depend on the open question of research 22.
- Fix direction: document `'hidden'` for Vercel. One probe for all SDKs (see part B).
- Confidence: code-read + research.

### C15. TanStack Start, SolidStart 1: `sourcemaps.delete: false` publishes client maps with server function source

- Type: docs / risk.
- Affected: `@sentry/tanstackstart-react`, `@sentry/solidstart` (SolidStart 1). Option `sourcemaps.delete: false`, or a user `build.sourcemap: true`.
- Evidence:
  - Default: the SDK deletes client maps after upload. Probes show 0 public maps.
  - Probe `$P/tanstack-sentry/` `sentry-keep`: `.output/public/assets/index-*.js.map` has `sourcesContent` with the server function text (`probe: server function error`). Probe `$P/ss1-sentry/` `sentry-keep`: the same in `.output/public/_build/assets/index-*.js.map`. SolidStart 2 had none.
  - The client map includes the full original file. The file mixes client code and server function code.
- User impact: server-only code becomes public when users keep client maps. Users may not expect it.
- Fix direction: document it next to `sourcemaps.delete`. Optionally warn when maps are kept in a public dir.
- Confidence: probe-verified.

### C16. SolidStart 2: JSDoc of `makeAddSentryVitePluginSolidStart2` describes the wrong scope

- Type: docs.
- Affected: `@sentry/solidstart` (internal JSDoc).
- Evidence: `packages/solidstart/src/vite/sourceMaps.ts:137-138` says the plugin covers the client only and that the Nitro module uploads the server. The code (`:183-193`) and the probes (C1, C2) show that the plugin also injects and uploads in the `ssr` and `nitro` environments. The comment at `:28-35` has the same assumption.
- User impact: none directly. The comment hides C1 and C2 from maintainers.
- Fix direction: fix the code (C1, C2), then make the comment match.
- Confidence: probe-verified.

### C17. SolidStart 2: no server setup without `nitro/vite`

- Type: gap / docs.
- Affected: `@sentry/solidstart`, SolidStart 2 apps that do not use `nitro/vite`.
- Evidence: the server init, release and source map steps for the server go through `makeSentryNitroPlugin` (`vite/sentrySolidStart.ts:146-180`) and `@sentry/nitro`. Without Nitro, only the Vite `ssr` environment upload is left, and nothing adds the server init.
- User impact: unclear setup for that case. Low, if SolidStart 2 always uses Nitro in practice.
- Fix direction: document that `nitro/vite` is required, or warn when the plugin finds no Nitro.
- Confidence: code-read. Not probed.

## Checked, no problem

- TanStack Start service exclusion. The bundler plugin skips `ssr` service environments (`sourceMaps.ts:143`). Probe: service files have no snippets. Final chunks get one fresh debug ID in the `nitro` environment.
- TanStack Start `vercel` copies. Injection is in `renderChunk` of the `nitro` environment and map assets drop before the write. So the preset copies have the same IDs and no maps (code-read; part A has the same result for `sentryVitePlugin`). Part A, A3 does not apply.
- TanStack Start respects a user `sourcemap` in all Nitro config places (probe `sentry-user-true`: maps kept, `//# sourceMappingURL` present, chain correct).
- TanStack Start skips the server instrumentation for `node === false` (Cloudflare) and in dev (`serverInstrumentation.ts:51-57`).
- TanStack Start transform plugins (`sentry-vite-transform`, auto-instrument middleware) do not need input maps. The rewriter skips handlers that are already wrapped.
- SolidStart 2 default `'hidden'` avoids the research 24 bug (probe `sentry-default`, chain correct to `src/lib/boom.ts:4:8`).
- SolidStart 2 has its own orchestrion Vite plugin (`vite/sentrySolidStart.ts:63`). Part A, A4 (no orchestrion from `@sentry/nitro` with the `vite` builder) does not apply to SolidStart 2.
- Client maps are deleted by default in all three setups.
- The top-level `build.sourcemap: 'hidden'` that SolidStart 2 and TanStack Start set reaches only the client. Nitro sets the server environments from `nitro.options.sourcemap` (research 03).
- SolidStart 1 `instrument.server.mjs`: the copy in `close` is byte-identical to the router output. Its snippet `c928a08a` matches the uploaded intermediate. Correct.
- SolidStart 1 dynamic `import()` wrapper re-exports the named bindings of the entry (`config/wrapServerEntryWithDynamicImport.ts`). Research 25 finds no problem with this shape.
- SolidStart 1 top-level import of the instrument file adds a line to `index.mjs`. Research 14 finding 2: no column or line problem, and `index.mjs` has no useful map anyway (C3).
- Vite 7: not applicable. TanStack Start plugin core needs `vite >=8.0.0`. SolidStart 2 needs `^8 || ^9`.
- Dev mode: the TanStack Start and SolidStart 2 source map plugins are build-only.

## Not checked

- Presets other than `node-server` in a build. `vercel` and `cloudflare-module` items are code-read.
- How Sentry picks an artifact when two uploads share a debug ID (C1, C2).
- The orchestrion Vite plugin in the `ssr` service environment (`packages/server-utils/src/orchestrion/bundler/vite.ts`). It applies to all server environments. Part A lists the same open point.
- SolidStart 2 with Rsbuild or other bundlers.
- A real Sentry upload. All probes used a fake URL.

## For parts A and B

- Part A, `@sentry/nitro`:
  - C2: `injectDebugIds` in `compiled` adds a second snippet to files that already have one, and the old snippet wins at runtime. Decide if it should skip those files, or if the hosts must not inject in the `nitro` environment.
  - C8: the TanStack Start service map join could move to `@sentry/nitro` for Nitro older than `3.0.261211-rc`.
  - C13: check if the `@sentry/nitro` runtime plugin (used by SolidStart 2) guards the `nitro-prerender` preset. Part A, A6 covers only `sentryNitro()`.
  - C10 gives probe evidence for A17: the Vite plugin upload scans traced `node_modules` (92 log lines).
  - A9 (maps deleted after a failed upload) also occurs in every SolidStart 2 probe here.
- Part B, `@sentry/nuxt`: none of C1 to C17 is Nuxt-specific. B1 (Vercel remap) and B4 (Nitro 2 + Wrangler) also apply to SolidStart 1, which runs on nitropack 2 through vinxi.
