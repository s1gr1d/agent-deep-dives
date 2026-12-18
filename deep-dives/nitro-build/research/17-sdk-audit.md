# 17: Where our build-side code disagrees with the findings

Ticket: [17-sdk-audit](../issues/17-sdk-audit.md).

Three agents compared the build-side SDK code on `origin/develop` with the findings on the map. Part A and part B read `86407bb3eb`. Part C read `94d01692f1`, the current `origin/develop`. The parts report no build-side change between these two commits. Each part has its own probes in `~/Documents/DEV/nitro-probes/` (`audit17a-*`, `audit17b/`, `ss1-sentry/`, `ss2-sentry*/`, `tanstack-sentry/`).

- [17a](17a-audit-nitro-bundler-plugins.md) (A1 to A17): `@sentry/nitro`, the Vite and Rollup plugins of `@sentry/bundler-plugins`, `@sentry/server-runtime-injection`, and `sentryNitro()` / `sentryVitePlugin` from `@sentry/node` (code in `packages/server-utils/src/nitro/`).
- [17b](17b-audit-nuxt.md) (B1 to B14): `@sentry/nuxt`. The probe did not install the SDK. It shows the Nuxt input and output that the SDK code acts on.
- [17c](17c-audit-solidstart-tanstack.md) (C1 to C17): `@sentry/solidstart` (SolidStart 1 and 2) and `@sentry/tanstackstart-react`. The probes use the published 11.27.0 SDKs with a fake upload URL.

This file merges the 48 part items into 38 candidates. The order inside a theme is not a rank. The next ticket (HITL) ranks them. A severity hint is only a hint.

Terms: "Vite service" is the Nitro `ssr` service environment, which Nitro builds first and then bundles again in the `nitro` environment. "Probe-verified" means that a probe shows the behavior. If only part of an item is verified, the confidence line says which part.

## Merged candidates

### Debug IDs

#### I1 [A2, C1] Vite plugin injects debug IDs in the Nitro `ssr` service, and final server chunks keep them

- Type: bug. Severity hint: high (default setup of SolidStart 2).
- Affected: `@sentry/solidstart` (SolidStart 2 + `nitro/vite`), `sentryVitePlugin` from `@sentry/node/vite`, every plugin on `_createRollupPluginInternals` with `buildTool: 'vite'`. Nitro 3 rc, Vite 8, plugin mode, all presets. Only apps with a Vite service. TanStack Start already excludes the service (`isNitroService`).
- Impact: two different maps go up under one debug ID, so Sentry can resolve a final-chunk frame against the service file and show wrong lines.
- Confidence: probe-verified (IDs and staged uploads). The choice that Sentry makes between two artifacts with one ID is not verified.
- Evidence: [A2], [C1].

#### I2 [C2] SolidStart 2: `@sentry/nitro` adds a second debug ID, and the old one wins at runtime

- Type: bug. Severity hint: high (default setup; no uploaded file matches the runtime ID exactly).
- Affected: `@sentry/solidstart`, SolidStart 2 + `nitro/vite`, all presets, default options.
- Impact: events carry the stale service ID, so server frames resolve to the wrong file or one line off, and each build uploads the server output two times.
- Confidence: probe-verified (runtime check with `getFilenameToDebugIdMap`).
- Evidence: [C2]. The mechanism (the bundler plugin skips chunks that have a snippet, `injectDebugIds` in `compiled` does not) is in [A2]. Part C asks part A to decide if `injectDebugIds` must skip files that already have a snippet.

#### I3 [A3, B13] Steps in Nitro `compiled` miss the vercel `.func` copies

- Type: bug. Severity hint: medium (only `functionRules`, matched ISR routes and the cron function).
- Affected: `@sentry/nitro` (and so SolidStart 2), `sentryNitro()`: no debug IDs and no map deletion in the copies. `@sentry/nuxt` on Nitro 3: map deletion only, because Nuxt injects in the bundler. Nitro 3, `vercel`, all modes. Not TanStack Start and not `sentryVitePlugin`, which inject in `renderChunk`. With I2, the SolidStart 2 copies have only the stale service snippet.
- Impact: errors from the copied functions arrive without `debug_meta` and stay unmapped, and the copies ship non-public maps.
- Confidence: probe-verified for `@sentry/nitro` and `sentryNitro()`. Nuxt is code-read.
- Evidence: [A3], [B13], [C2] (vercel note).

#### I4 [C3] SolidStart 1: server debug IDs and uploads belong to `.vinxi/build`, not to the final Nitro output

- Type: bug. Severity hint: high (no server frame resolves in the default setup; SolidStart 1 is in maintenance).
- Affected: `@sentry/solidstart` `withSentry`, SolidStart 1 (vinxi 0.5, nitropack 2), all presets, default options.
- Impact: server stack traces never resolve to source, and the final maps ship in `.output/server` with a `sourceMappingURL`.
- Confidence: probe-verified.
- Evidence: [C3].

#### I5 [B4] Nitro 2 on `cloudflare-module`: uploaded maps do not describe the Worker that Wrangler deploys

- Type: risk. Severity hint: medium (Nitro 2 Cloudflare apps only).
- Affected: `@sentry/nuxt` on Nuxt 4 + nitropack 2, and `@sentry/solidstart` on SolidStart 1 (nitropack 2 through vinxi). Embedded mode, `cloudflare-module` with the default Wrangler bundling.
- Impact: Worker errors show minified frames, or frames mapped through the map of the wrong chunk, because Wrangler bundles all chunks into one `index.js`.
- Confidence: code-read, plus the standalone probe of research 14 (native debug IDs, no SDK snippet).
- Evidence: [B4], part C "For parts A and B".

### Source map settings and chain

#### I6 [A1] `sentryVitePlugin` leaves `nitro.options.sourcemap` unset, so SSR maps stop at the Vite service file

- Type: bug. Severity hint: medium (only Nitro apps with a Vite service).
- Affected: `sentryVitePlugin` from `@sentry/node/vite` (and hosts that use it). Nitro 3 rc, plugin mode and CLI mode with the `vite` builder, Vite 8 (Vite 7 probable), all presets.
- Impact: SSR frames point into `node_modules/.nitro/vite/services/ssr/index.js`, not `src/`, and are probably not in-app.
- Confidence: probe-verified.
- Evidence: [A1].

#### I7 [C5] SolidStart 2: `sourcemaps.delete: true` removes the service maps before Nitro joins them

- Type: bug. Severity hint: medium (opt-in option, same fix as I1).
- Affected: `@sentry/solidstart`, SolidStart 2 + `nitro/vite`, with `sourcemaps.delete: true` or a delete glob that matches the service dir.
- Impact: final server maps stop at the service file, so frames show bundled service code.
- Confidence: probe-verified.
- Evidence: [C5].

#### I8 [C6, C8] No service map join on Nitro older than `3.0.261211-rc`; TanStack Start has a join that other SDKs could share

- Type: gap (with an opportunity). Severity hint: medium (affects versions in the `@sentry/nitro` peer range, and the E2E app pins one).
- Affected: `@sentry/solidstart` on SolidStart 2 with Nitro 3 betas and `3.0.261103-rc` or older. `sentryVitePlugin` users with a Vite service on the same versions (code-read). `@sentry/tanstackstart-react` has its own join (`makeComposeNitroServiceSourceMapsPlugin`), which is not necessary on `261211-rc`.
- Impact: on these Nitro versions, SolidStart 2 server frames stop at the service file.
- Confidence: probe-verified.
- Evidence: [C6], [C8].

#### I9 [C7] SolidStart 2: Nitro `sourcemap: true` gives double-mapped server maps

- Type: risk. Severity hint: low (the SDK default `'hidden'` avoids it).
- Affected: `@sentry/solidstart`, SolidStart 2 + `nitro/vite` on `3.0.261211-rc`, when the Nitro `sourcemap` is `true` (a user value, or a value that I14 lets through).
- Impact: vite-plugin-solid applies the service map a second time, so server frames map to wrong positions or do not map.
- Confidence: probe-verified.
- Evidence: [C7]. Cause in research 24.

#### I10 [B3] Nuxt: the "source maps not set" path never runs

- Type: bug. Severity hint: high (every Nuxt app, every version and preset).
- Affected: `@sentry/nuxt`, Nuxt 3, 4 and 5, both Nitro majors, all modes and presets.
- Impact: the SDK treats Nuxt's resolved defaults as user values, so server maps with full `sourcesContent` stay visible and ship, and client maps are never made or uploaded while each build prints a false "disabled" warning.
- Confidence: probe-verified (Nuxt resolved config). The SDK reaction is code-read.
- Evidence: [B3].

#### I11 [B2, B9] Nuxt + Nitro 3: the SDK reads and writes only the Nitro 2 `sourceMap` key

- Type: bug. Severity hint: medium (all Nuxt + Nitro 3 builds, but frames still resolve).
- Affected: `@sentry/nuxt` on Nitro 3 (Nuxt 4 with `nitro`, Nuxt 5), embedded and plugin mode, all presets.
- Impact: `sourcemap.server: 'hidden'` gives linked maps, `sourcemaps.delete: true` leaves a `sourceMappingURL` to a deleted file, and each build prints a false "conflicting settings" warning.
- Confidence: probe-verified (Nuxt side). The SDK reaction is code-read.
- Evidence: [B2], [B9].

#### I12 [B10] Nuxt 5: the source map validation plugin checks the wrong side

- Type: bug. Severity hint: low (wrong warning only).
- Affected: `@sentry/nuxt`, Nuxt 5 + Nitro 3 (Vite environment API).
- Impact: a false warning when client and server settings differ, and no check of the server side.
- Confidence: code-read.
- Evidence: [B10].

#### I13 [B14] Nuxt + Nitro 3: user overrides in `nitro.rolldownConfig` are invisible to the SDK

- Type: gap. Severity hint: low (only users who set `rolldownConfig`).
- Affected: `@sentry/nuxt` on Nitro 3 with the Rolldown builder or in plugin mode.
- Impact: the SDK can delete maps that the user asked for, and a user `sourcemapExcludeSources: true` removes context lines.
- Confidence: code-read.
- Evidence: [B14].

#### I14 [C4] SolidStart 2: the SDK ignores `sourcemap` in `nitro({...})` and `nitro.config.ts`

- Type: bug. Severity hint: medium (users cannot keep or turn off server maps where Nitro documents it).
- Affected: `@sentry/solidstart`, SolidStart 2 + `nitro/vite`, all presets.
- Impact: the SDK deletes maps that the user asked for, overrides a user `false`, and lets a user `true` through to I9.
- Confidence: probe-verified.
- Evidence: [C4].

#### I15 [C9] TanStack Start: the user `sourcemap` lookup reads the internal `nitro.options._c12`

- Type: risk. Severity hint: low (works today; breaks only on a Nitro change).
- Affected: `@sentry/tanstackstart-react` with `nitro/vite`.
- Impact: if Nitro renames `_c12`, server maps stop without a warning.
- Confidence: code-read.
- Evidence: [C9].

#### I16 [A8] No `sourcesContent` with the `rollup` builder and with Vite 7

- Type: gap. Severity hint: low (frames resolve; only context lines are missing).
- Affected: `@sentry/nitro`, `sentryNitro()`, `sentryVitePlugin`. Nitro 3, CLI mode with `builder: 'rollup'`, plugin mode with Vite 7, all presets. Not Nuxt, SolidStart 2 or TanStack Start, which need Vite 8.
- Impact: Sentry shows the original file and line, but no source context.
- Confidence: code-read for the SDK. The map content is probe-verified in research 14.
- Evidence: [A8].

#### I17 [A13, B1, C14] On Vercel, visible server maps turn on runtime remapping, so frames arrive pre-mapped

- Type: risk. Severity hint: high (default for Nuxt + Nitro 3 on Vercel; the effect on Sentry processing is not verified).
- Affected: Nitro 3, `vercel`, all modes. `@sentry/nuxt` with default settings (Nuxt resolves `sourcemap.server: true`, see I10). `@sentry/nitro`, `sentryNitro()`, `@sentry/solidstart` (SolidStart 2) and `@sentry/tanstackstart-react` only with a user `sourcemap: true`. The SDK default `'hidden'` is safe.
- Impact: frames have paths such as `/server/api/x.ts:11:10` that exist nowhere, context lines are missing, and the debug ID match is not tested.
- Confidence: probe-verified for the build output (Nuxt and `@sentry/nitro`). The runtime effect comes from the standalone probe of research 22, not with an SDK.
- Evidence: [A13], [B1], [C14].

### Upload timing and hooks

#### I18 [A9] `@sentry/nitro` deletes server maps when the upload failed

- Type: bug. Severity hint: medium (one failed upload loses the maps of that release).
- Affected: `@sentry/nitro` and `@sentry/solidstart` (SolidStart 2, through `setupSentryNitroModule`). Nitro 3, all modes. The `server-utils` module has the fix.
- Impact: after a network or auth error, the user cannot upload the maps by hand, so frames stay unmapped.
- Confidence: code-read. Part C saw it in every SolidStart 2 probe (fake upload URL).
- Evidence: [A9], part C "For parts A and B".

#### I19 [A10] `sourcemaps.rewriteSources` has no effect in the Nitro modules

- Type: bug. Severity hint: low (no default case needs the hook).
- Affected: `@sentry/nitro`, `@sentry/solidstart` (SolidStart 2), `sentryNitro()`. All modes.
- Impact: a user hook is ignored without a warning, and uploaded `sources` keep Nitro's relative paths.
- Confidence: code-read.
- Evidence: [A10].

#### I20 [A17, C10] The server upload scans traced `.output/server/node_modules`

- Type: risk. Severity hint: low (slower builds and noisy logs).
- Affected: direct upload of `serverDir` (`@sentry/nitro`, `sentryNitro()`) and the Vite plugin upload (`@sentry/tanstackstart-react`, SolidStart 2). Also `@sentry/nuxt` on Nitro 2, which traces every package. Presets that trace packages (`node-server`, `vercel`).
- Impact: the build reads and maybe uploads third-party files without debug IDs (92 "Could not determine debug ID" lines in the TanStack probe).
- Confidence: probe-verified (scan and log lines). What the `sentry` CLI uploads in the end is not verified.
- Evidence: [A17], [C10], part B "For other parts".

#### I21 [A11] `@sentry/nitro` ignores `release.inject`, `bundleSizeOptimizations` and `moduleMetadata`

- Type: gap. Severity hint: medium (events have no release unless the user sets it in `Sentry.init` or the environment).
- Affected: `@sentry/nitro`, and `@sentry/solidstart` (SolidStart 2) through `setupSentryNitroModule`. All modes.
- Impact: documented options do nothing, and nothing warns.
- Confidence: code-read.
- Evidence: [A11].

#### I22 [A12] `@sentry/nitro` uses the deprecated `rollup:before` hook on Nitro 3

- Type: risk. Severity hint: low (a warning today; a silent break when Nitro removes the shim).
- Affected: `@sentry/nitro` with the `rolldown` or `rollup` builder, Nitro 3 rc. Also `onNitroBundlerConfig` in `server-utils` on a `-beta` Nitro 3, which falls back to `rollup:before` (Nuxt uses it only in the deprecated `top-level-import` mode).
- Impact: a deprecation warning on every build, and dependency instrumentation stops without an error when the shim goes.
- Confidence: probe-verified (warning in the build log).
- Evidence: [A12], part B "For other parts".

### Server init order

#### I23 [A14, B11, C12] Server init in a Nitro runtime plugin runs after bundled libraries, externals and global middleware

- Type: risk (with an opportunity). Severity hint: medium (build-time orchestrion covers the bundled drivers, so the gap is small today).
- Affected: `sentryNitro()`, `@sentry/nuxt` (default inject mode, both Nitro majors), `@sentry/solidstart` (SolidStart 2), `@sentry/tanstackstart-react`. Node presets.
- Impact: errors while middleware or library modules load are not captured, and libraries outside the orchestrion list (OpenTelemetry-only integrations, static ESM externals) get no spans and no warning.
- Confidence: code-read. The order is probe-verified in research 21, not with an SDK.
- Opportunity: the dynamic entry wrapper (`await import()` plus re-exports) runs init first on Node, Vercel and workerd (research 21, 22, 25).
- Evidence: [A14], [B11], [C12].

#### I24 [A5] `@sentry/nitro` `--import` init needs `node_modules` that `.output` does not ship

- Type: gap. Severity hint: high (the documented init path; on Vercel the file must be in the function dir).
- Affected: `@sentry/nitro`, Nitro 3, all modes, Node presets.
- Impact: a deploy of only `.output` cannot start with the flag, or runs without init; when the flag works, the process has two copies of `@sentry/core`.
- Confidence: probe-verified for the output layout. The start failure is inferred, not run.
- Evidence: [A5].

#### I25 [B6] Nuxt: deprecated `experimental_dynamic-import` drops the entry exports on Nitro 3

- Type: bug. Severity hint: medium (deprecated option, but every Vercel request fails).
- Affected: `@sentry/nuxt` on Nitro 3, presets whose entry exports a handler (`vercel`, `cloudflare-module`). Users of `autoInjectServerSentry: 'experimental_dynamic-import'`.
- Impact: the function has no usable handler, so requests fail.
- Confidence: code-read.
- Evidence: [B6].

#### I26 [B7] Nuxt: deprecated `top-level-import` edits `index.mjs` after the map upload

- Type: bug. Severity hint: low (deprecated option).
- Affected: `@sentry/nuxt`, both Nitro majors, mainly `node-server` and `vercel`. Users of `autoInjectServerSentry: 'top-level-import'`.
- Impact: frames in `index.mjs` map one or two lines off, and copied Vercel functions start without the SDK.
- Confidence: code-read, plus the probe of research 23 (Nitro `close` runs two times).
- Evidence: [B7].

#### I27 [B12] Nuxt + Nitro 3 on Cloudflare: the Worker wrapper reads the entry before the preset replaces it

- Type: risk. Severity hint: medium (the SDK does not start, but only apps with a `server.*` entry file).
- Affected: `@sentry/nuxt`, Nitro 3, `cloudflare-module`, apps where Nitro detects a server entry.
- Impact: `withSentry` does not wrap the Worker, and nothing warns.
- Confidence: code-read.
- Evidence: [B12].

### Dependency bundling and instrumentation

#### I28 [A4] `@sentry/nitro` adds no build-time instrumentation with the `vite` builder

- Type: gap. Severity hint: high (no spans from instrumented libraries in the default Nitro Vite app).
- Affected: `@sentry/nitro` `withSentryConfig`. Nitro 3, plugin mode and CLI mode with the `vite` builder, Node presets. Not SolidStart 2, which has its own orchestrion Vite plugin.
- Impact: `pg`, `ioredis`, `express` and other instrumented libraries give no spans and no captured errors, and nothing warns.
- Confidence: code-read (an E2E test comment states it).
- Evidence: [A4].

#### I29 [A7] Bundled runtime channel injection warns on every start on Node older than 24.13

- Type: bug. Severity hint: medium (always-on warning on Node 22 LTS that tells users the deploy is broken).
- Affected: `sentryNitro()` with `sentry.server.config.*`, `@sentry/nitro`, and any Nitro 3 app that calls `Sentry.init` from bundled code. Node 20, 22, and 24 before 24.13. `node-server` and `vercel`. Not Nuxt, which keeps the package external.
- Impact: a mostly false warning on each start, and traced externals lose runtime instrumentation.
- Confidence: probe-verified.
- Evidence: [A7].

#### I30 [B8] Nuxt on Cloudflare: orchestrion is skipped when Nitro gets the preset from the environment

- Type: bug. Severity hint: medium (Workers Builds and `NITRO_PRESET` users).
- Affected: `@sentry/nuxt`, both Nitro majors, Cloudflare presets set through `NITRO_PRESET` or provider detection.
- Impact: no build-time instrumentation for database and cache drivers, or the Node `diagnostics_channel` module on workerd.
- Confidence: code-read.
- Evidence: [B8].

#### I31 [C11] TanStack Start: the server output has two copies of `@sentry/core`

- Type: risk. Severity hint: low (no functional break found).
- Affected: `@sentry/tanstackstart-react` with `nitro/vite`. A related two-copy case for `@sentry/nitro` with `--import` is in I24.
- Impact: a larger server bundle, and future module-level state would not be shared.
- Confidence: probe-verified (bundle content).
- Evidence: [C11].

### Prerender and dev

#### I32 [A6, C13] `Sentry.init` runs during the Nitro prerender build

- Type: bug. Severity hint: high (build-time events go into the production project).
- Affected: `sentryNitro()` and the Nitro module of `sentryVitePlugin` (probe-verified), `@sentry/tanstackstart-react` with Nitro prerender routes (code-read). Nitro 3, all modes. Not `@sentry/nuxt`, which has a runtime guard. `@sentry/solidstart` (SolidStart 2) is not checked.
- Impact: with a real DSN, each build sends transactions, sessions and errors for the prerender requests from the build machine.
- Confidence: probe-verified for `sentryNitro()`. TanStack Start is code-read.
- Evidence: [A6], [C13].

#### I33 [B5] Nuxt: the Sentry Rollup plugin also uploads the prerender bundle

- Type: bug. Severity hint: medium (extra uploads and duplicate release steps on every prerendering build).
- Affected: `@sentry/nuxt`, Nuxt 4 + Nitro 2, Nuxt 4 + Nitro 3, Nuxt 5 + Nitro 3, all presets, apps with at least one prerendered route. The root cause is in the Rollup plugin of `@sentry/bundler-plugins` (no prerender guard). Vite-plugin hosts are not affected, because the prerender bundle runs no Vite plugins.
- Impact: longer builds, uploads of code that never runs in production, and release steps (and `release.deploy`) run two times, the first before the final bundle exists.
- Confidence: probe-verified (plugin reaches the child). The upload is code-read.
- Evidence: [B5].

#### I34 [A15] `nitro dev` errors have no in-app frames

- Type: opportunity. Severity hint: low (dev only).
- Affected: `@sentry/nitro` and `sentryNitro()`, CLI mode dev, Nitro 3. Not plugin-mode dev and not `nuxi dev`.
- Impact: dev issues show bundle lines under `node_modules/.nitro/dev`.
- Confidence: code-read. The dev frames are probe-verified in research 15.
- Evidence: [A15].

### Docs

#### I35 [C15] Kept client maps publish server function source

- Type: docs (with a risk). Severity hint: medium (server-only code becomes public).
- Affected: `@sentry/tanstackstart-react` and `@sentry/solidstart` (SolidStart 1) with `sourcemaps.delete: false` or a user `build.sourcemap: true`. The default deletes client maps.
- Impact: `.output/public` maps contain the server function text in `sourcesContent`.
- Confidence: probe-verified.
- Evidence: [C15].

#### I36 [A16] No Sentry setup for Nitro on `cloudflare-module`

- Type: gap / docs. Severity hint: medium (adding the Node module breaks the build).
- Affected: `@sentry/nitro` and `sentryNitro()`, Nitro 3, `cloudflare-module`.
- Impact: a Nitro app on Cloudflare has no documented Sentry path.
- Confidence: probe (build failure only).
- Evidence: [A16].

#### I37 [C17] SolidStart 2: no server setup without `nitro/vite`

- Type: gap / docs. Severity hint: low (SolidStart 2 apps almost always use Nitro).
- Affected: `@sentry/solidstart`, SolidStart 2 apps without `nitro/vite`.
- Impact: no server init and no server map step, and nothing warns.
- Confidence: code-read.
- Evidence: [C17].

#### I38 [C16] SolidStart 2: JSDoc of `makeAddSentryVitePluginSolidStart2` describes the wrong scope

- Type: docs. Severity hint: low (internal comment).
- Affected: `@sentry/solidstart` internals.
- Impact: none for users. The comment hides I1 and I2 from maintainers.
- Confidence: probe-verified (the code does more than the comment says).
- Evidence: [C16].

### Count per theme

| Theme | Candidates |
| --- | --- |
| Debug IDs | 5 (I1 to I5) |
| Source map settings and chain | 12 (I6 to I17) |
| Upload timing and hooks | 5 (I18 to I22) |
| Server init order | 5 (I23 to I27) |
| Dependency bundling and instrumentation | 4 (I28 to I31) |
| Prerender and dev | 3 (I32 to I34) |
| Docs | 4 (I35 to I38) |
| Total | 38 |

## Cross-cutting patterns

- Each SDK sets server source maps for its own setup. No shared helper knows the Nitro major, the builder, or where the user put the value. Nuxt reads the resolved config and the Nitro 2 key, SolidStart 2 reads only the Vite `nitro` key, TanStack Start reads internal `_c12`, and `sentryVitePlugin` leaves the value unset (I6, I10, I11, I13, I14, I15, I16).
- Debug ID injection runs in an intermediate build. The Vite plugin applies to every server environment, and the bundler plugin keeps an old snippet. So a stale ID wins over the final one (I1, I2, I4, I7). TanStack Start has the fix (`isNitroService`), but it is not shared.
- Work in a Nitro `compiled` or Nuxt `close` hook happens outside the bundler and after the preset copies. The direct upload path skips bundler-plugin features that users configure (I3, I18, I19, I20, I21, I26).
- The Nitro prerender build is a second Nitro instance with the same modules. Each SDK guards each step by itself, and most steps have no guard (I32, I33).
- Nitro 3 bundles `@sentry/*` and runs runtime plugins late. Files that must stay external (the `--import` init, `@sentry/server-runtime-injection`) are missing, and init comes after the libraries (I23, I24, I29, I31).
- A fix often exists in one package but not in its siblings: the service exclusion and service map join (TanStack Start), the upload-failure guard and `onNitroBundlerConfig` (`server-utils`), the prerender runtime guard and `traceDeps` entry (Nuxt).

## Open checks

These items need a probe with the real SDK and, where noted, a real upload or deploy.

1. Which artifact does Sentry use when two uploads share one debug ID? Needed for I1 and I2. All part C probes used a fake upload URL.
2. Does debug ID lookup still match pre-mapped Vercel frames, and what does Sentry processing do with them? Needed for I17. One probe covers all SDKs. Also a real Vercel deploy for I3.
3. Does the Sentry snippet survive the Nitro 2 Wrangler re-bundle, and which debug ID wins? Needed for I5. Part B ran no `cloudflare-module` build.
4. Does the `sentry` CLI 0.50.0 skip `node_modules` in a direct folder upload, and what does it upload in the end? Needed for I20.
5. Does a `.output`-only deploy fail to start with `--import @sentry/nitro/import`? Needed for I24. Part A inferred it and did not run it.
6. Does the `@sentry/solidstart` (SolidStart 2) runtime init guard the `nitro-prerender` preset? Does TanStack Start init run in a Nitro prerender build? Needed for I32.
7. Do plugins that `@sentry/nuxt` adds to `rollupConfig.plugins` in `nitro:init` (map deletion plugin, deprecated wrapper) also reach the prerender child? Related to I33.
8. Does the orchestrion Vite plugin (`packages/server-utils/src/orchestrion/bundler/vite.ts`) transform in both the `ssr` service and the `nitro` environment? Parts A and C both list it.
9. Part B items with code-read confidence need a build with the real `@sentry/nuxt`: I25 (B6), I26 (B7), I30 (B8), I12 (B10), I27 (B12), I13 (B14). The part B probe did not install the SDK.
10. Part C built only `node-server`. The `vercel` and `cloudflare-module` items for SolidStart and TanStack Start are code-read (I3 for SolidStart 2, I17).
11. Does `process.setSourceMapsEnabled(true)` in the `nitro dev` worker give in-app frames? Needed for I34.
12. SolidStart 2 without `nitro/vite` was not built (I37).

[A1]: 17a-audit-nitro-bundler-plugins.md#a1-nitro-sentryviteplugin-stops-ssr-server-maps-at-node_modulesnitroviteservices
[A2]: 17a-audit-nitro-bundler-plugins.md#a2-nitro-sentryviteplugin-gives-final-ssr-chunks-the-debug-id-of-the-ssr-service-build
[A3]: 17a-audit-nitro-bundler-plugins.md#a3-nitro-debug-ids-miss-the-vercel-func-copies
[A4]: 17a-audit-nitro-bundler-plugins.md#a4-nitro-sentrynitro-adds-no-build-time-instrumentation-with-the-vite-builder
[A5]: 17a-audit-nitro-bundler-plugins.md#a5-nitro-sentrynitro-init-needs-node_modules-that-output-does-not-ship
[A6]: 17a-audit-nitro-bundler-plugins.md#a6-nitro-sentrynitro-runs-sentryinit-during-the-prerender-build
[A7]: 17a-audit-nitro-bundler-plugins.md#a7-nitro-bundled-runtime-channel-injection-warns-on-every-start-on-node--2413
[A8]: 17a-audit-nitro-bundler-plugins.md#a8-nitro-no-sourcescontent-with-the-rollup-builder-and-with-vite-7
[A9]: 17a-audit-nitro-bundler-plugins.md#a9-nitro-sentrynitro-deletes-server-maps-when-the-upload-failed
[A10]: 17a-audit-nitro-bundler-plugins.md#a10-nitro-sourcemapsrewritesources-has-no-effect-in-the-nitro-modules
[A11]: 17a-audit-nitro-bundler-plugins.md#a11-nitro-sentrynitro-ignores-releaseinject-bundlesizeoptimizations-and-modulemetadata
[A12]: 17a-audit-nitro-bundler-plugins.md#a12-nitro-sentrynitro-uses-the-deprecated-rollupbefore-hook-on-nitro-3
[A13]: 17a-audit-nitro-bundler-plugins.md#a13-nitro-on-vercel-a-user-sourcemap-true-gives-pre-mapped-frames
[A14]: 17a-audit-nitro-bundler-plugins.md#a14-nitro-sentrynitro-init-runs-after-bundled-libraries-externals-and-global-middleware
[A15]: 17a-audit-nitro-bundler-plugins.md#a15-nitro-nitro-dev-errors-have-no-in-app-frames
[A16]: 17a-audit-nitro-bundler-plugins.md#a16-nitro-no-sentry-setup-for-the-cloudflare-module-preset
[A17]: 17a-audit-nitro-bundler-plugins.md#a17-nitro-the-direct-upload-of-serverdir-has-no-default-ignore-for-traced-node_modules
[B1]: 17b-audit-nuxt.md#b1-nuxt--nitro-3-on-vercel-default-server-maps-turn-on-vercel-runtime-remapping
[B2]: 17b-audit-nuxt.md#b2-nuxt--nitro-3-sourcemapserver-hidden-gives-linked-server-maps
[B3]: 17b-audit-nuxt.md#b3-nuxt-the-sdks-source-maps-not-set-path-never-runs
[B4]: 17b-audit-nuxt.md#b4-nuxt--nitro-2-on-cloudflare-module-uploaded-maps-do-not-describe-the-deployed-worker
[B5]: 17b-audit-nuxt.md#b5-nuxt-the-sentry-rollup-plugin-also-uploads-the-prerender-bundle
[B6]: 17b-audit-nuxt.md#b6-deprecated-experimental_dynamic-import-drops-the-entry-exports-on-nitro-3
[B7]: 17b-audit-nuxt.md#b7-deprecated-top-level-import-edits-indexmjs-after-the-map-upload
[B8]: 17b-audit-nuxt.md#b8-nuxt-on-cloudflare-orchestrion-is-skipped-when-nitro-resolves-the-preset-from-the-environment
[B9]: 17b-audit-nuxt.md#b9-nuxt--nitro-3-false-conflicting-settings-warning-on-every-production-build
[B10]: 17b-audit-nuxt.md#b10-nuxt-5-plugin-mode-the-source-map-validation-plugin-checks-the-wrong-side
[B11]: 17b-audit-nuxt.md#b11-nuxt-server-init-runs-after-libraries-externals-and-global-middleware
[B12]: 17b-audit-nuxt.md#b12-nuxt--nitro-3--cloudflare-the-worker-wrapper-reads-the-entry-before-the-preset-can-replace-it
[B13]: 17b-audit-nuxt.md#b13-nuxt--nitro-3--vercel-copied-func-dirs-keep-server-maps-that-the-sdk-deletes-elsewhere
[B14]: 17b-audit-nuxt.md#b14-nuxt--nitro-3-user-overrides-in-nitrorolldownconfig-are-invisible-to-the-sdk
[C1]: 17c-audit-solidstart-tanstack.md#c1-solidstart-2-final-server-chunks-get-the-debug-ids-of-the-nitro-ssr-service-build
[C2]: 17c-audit-solidstart-tanstack.md#c2-solidstart-2-sentrynitro-injects-a-second-debug-id-and-the-old-one-wins-at-runtime
[C3]: 17c-audit-solidstart-tanstack.md#c3-solidstart-1-server-debug-ids-and-uploads-belong-to-vinxibuild-not-to-the-final-nitro-output
[C4]: 17c-audit-solidstart-tanstack.md#c4-solidstart-2-the-sdk-ignores-sourcemap-in-nitro-and-nitroconfigts
[C5]: 17c-audit-solidstart-tanstack.md#c5-solidstart-2-sourcemapsdelete-true-removes-the-service-maps-before-nitro-joins-them
[C6]: 17c-audit-solidstart-tanstack.md#c6-solidstart-2-no-service-map-join-on-nitro-older-than-30261211-rc
[C7]: 17c-audit-solidstart-tanstack.md#c7-solidstart-2-sourcemap-true-gives-double-mapped-server-maps-vite-plugin-solid
[C8]: 17c-audit-solidstart-tanstack.md#c8-tanstack-start-move-the-nitro-service-map-join-into-a-shared-place
[C9]: 17c-audit-solidstart-tanstack.md#c9-tanstack-start-the-user-sourcemap-lookup-reads-the-internal-nitrooptions_c12
[C10]: 17c-audit-solidstart-tanstack.md#c10-tanstack-start-the-upload-scans-traced-outputservernode_modules
[C11]: 17c-audit-solidstart-tanstack.md#c11-tanstack-start-the-server-output-has-two-copies-of-sentrycore
[C12]: 17c-audit-solidstart-tanstack.md#c12-solidstart-2-tanstack-start-sentryinit-runs-after-bundled-libraries-and-externals
[C13]: 17c-audit-solidstart-tanstack.md#c13-tanstack-start-the-nitro-prerender-build-runs-the-server-instrumentation-plugin
[C14]: 17c-audit-solidstart-tanstack.md#c14-solidstart-2-tanstack-start-on-vercel-a-user-sourcemap-true-gives-pre-mapped-frames
[C15]: 17c-audit-solidstart-tanstack.md#c15-tanstack-start-solidstart-1-sourcemapsdelete-false-publishes-client-maps-with-server-function-source
[C16]: 17c-audit-solidstart-tanstack.md#c16-solidstart-2-jsdoc-of-makeaddsentryvitepluginsolidstart2-describes-the-wrong-scope
[C17]: 17c-audit-solidstart-tanstack.md#c17-solidstart-2-no-server-setup-without-nitrovite
