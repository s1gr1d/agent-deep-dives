# 18: Ranked SDK implications

Ticket: [18-rank-implications](../issues/18-rank-implications.md). Input: [17-sdk-audit](17-sdk-audit.md) (candidates I1 to I38). The user confirmed this list on 2026-12-17.

34 entries in four tiers. Four candidates are merged into other entries (I7, I12, I13, I38). No candidate is dropped. The ranking rules, the tier definitions and the decision log (with the reason for each decision) come after the list.

Each entry keeps its audit ID. "Verify first" names an open check in [17, Open checks](17-sdk-audit.md#open-checks). Low confidence does not lower the rank (rule 4). "Fix lives in" names packages, not a design. Where the shared code for Nitro-based SDKs lives is a decision for the follow-up architecture effort.

## P0: fix first

### P0-1. I32: `Sentry.init` runs during the Nitro prerender build

- Affected: `sentryNitro()` and the Nitro module of `sentryVitePlugin` (probe-verified). `@sentry/tanstackstart-react` with Nitro prerender routes (code-read). `@sentry/solidstart` (SolidStart 2) is not checked. Nitro 3, all modes, apps with at least one prerendered route. Not `@sentry/nuxt`, which has a runtime guard.
- Impact: with a real DSN, each build sends transactions, sessions and errors for the prerender requests from the build machine into the production project. Nothing warns.
- Evidence: [A6], [C13].
- Verify first: open check 6.
- Related: I33.
- Fix lives in: `server-utils` (`createSentryNitroModule`), `@sentry/tanstackstart-react`, and maybe `@sentry/solidstart`. The `@sentry/nuxt` guard shows the fix. One entry for more than one package, because the "done" state is the same: no init in a `nitro-prerender` instance.

### P0-2. I1 (merges I7): the Vite plugin injects debug IDs into the Nitro `ssr` service, and final server chunks keep them

- Affected: `@sentry/solidstart` (SolidStart 2 + `nitro/vite`), `sentryVitePlugin` from `@sentry/node/vite`, and every plugin on `_createRollupPluginInternals` with `buildTool: 'vite'`. Nitro 3 rc, Vite 8, plugin mode, all presets. Only apps with a Vite service. TanStack Start already excludes the service (`isNitroService`).
- Impact: two different maps go up under one debug ID, so Sentry can resolve a final-chunk frame against the service file and show wrong lines. With `sourcemaps.delete: true` (I7), the plugin also deletes the service maps before Nitro joins them, so the final server maps stop at the service file. Nothing warns.
- Evidence: [A2], [C1], [C5].
- Verify first: open check 1.
- Related: I2, I6.
- Fix lives in: `@sentry/bundler-plugins` (the Vite plugin skips the Nitro service environments). Move `isNitroService` out of `@sentry/tanstackstart-react` to a shared place.

### P0-3. I2 (merges I38): SolidStart 2, `@sentry/nitro` adds a second debug ID, and the old one wins at runtime

- Affected: `@sentry/solidstart`, SolidStart 2 + `nitro/vite`, all presets, default options.
- Impact: events carry the stale service ID, so server frames resolve to the wrong file or one line off. Each build uploads the server output two times. The JSDoc of `makeAddSentryVitePluginSolidStart2` describes the wrong scope and hides this from maintainers (I38). Fix the comment with the code.
- Evidence: [C2], [A2], [C16].
- Related: I1, I3. The I1 fix alone leaves two injectors in the `nitro` environment. Open question from part C: must `injectDebugIds` skip files that already have a snippet?
- Fix lives in: `@sentry/solidstart` (one owner for the `nitro` environment).

### P0-4. I5: Nitro 2 on `cloudflare-module`, uploaded maps do not describe the Worker that Wrangler deploys

- Affected: `@sentry/nuxt` on Nuxt 4 + nitropack 2 (the Nuxt 4 default), embedded mode, `cloudflare-module` with the default Wrangler bundling. The SolidStart 1 part is in P2-1 (I4).
- Impact: Wrangler bundles all chunks into one `index.js` and drops every `//# debugId=`. Worker errors show minified frames, or frames mapped through the map of the wrong chunk. Nothing warns.
- Evidence: [B4], research 14 finding 6.
- Verify first: open check 3.
- Fix lives in: `@sentry/nuxt` (set `no_bundle` through Nitro's Wrangler config, or warn).

### P0-5. I24: `@sentry/nitro` `--import` init needs `node_modules` that `.output` does not ship

- Affected: `@sentry/nitro`, Nitro 3, all modes, Node presets.
- Impact: a deploy of only `.output` (Docker image, Vercel function) cannot start with the documented `--import` flag (`ERR_MODULE_NOT_FOUND`), or the user drops the flag and runs without init. When the flag works, the process has two copies of `@sentry/core`.
- Place: the harm class is "breaks the app", but the reach is smaller than for the other P0 entries: only `.output`-only deploys that use `--import`.
- Evidence: [A5].
- Verify first: open check 5.
- Related: I29, I31.
- Fix lives in: `@sentry/nitro` (add `traceDeps` and ship the init file, as `@sentry/nuxt` does for `@sentry/server-runtime-injection`).

## P1

### P1-1. I10: Nuxt, the "source maps not set" path never runs

- Affected: `@sentry/nuxt`, Nuxt 3, 4 and 5, both Nitro majors, all modes and presets.
- Impact: Nuxt resolves `sourcemap` to `{ server: true, client: false }` before the SDK reads it, so the SDK treats the defaults as user values. No client maps are made or uploaded, each build prints a false "disabled" warning, and server maps with full `sourcesContent` stay linked and ship.
- Place: missing data in a default setup is P1. It is first in P1 because of its reach. It is not P0, because the warning makes it visible.
- Evidence: [B3].
- Related: I11, I17.
- Fix lives in: `@sentry/nuxt` (read the raw user value from the layer configs, as `tracingChannel.ts` does).

### P1-2. I28: `@sentry/nitro` adds no build-time instrumentation with the `vite` builder

- Affected: `@sentry/nitro` `withSentryConfig`, Nitro 3, plugin mode and CLI mode with the `vite` builder, Node presets. Not SolidStart 2, which has its own orchestrion Vite plugin.
- Impact: `pg`, `ioredis`, `express` and other instrumented libraries give no spans and no captured errors in the default Nitro Vite app. Nothing warns.
- Evidence: [A4].
- Related: open check 8 (the orchestrion Vite plugin must transform in the right environment).
- Fix lives in: `@sentry/nitro` (add the orchestrion Vite plugin from `server-utils`).

### P1-3. I17: on Vercel, visible server maps turn on runtime remapping, so frames arrive pre-mapped

- Affected: Nitro 3, `vercel`, all modes. `@sentry/nuxt` with default settings (because of I10). `@sentry/nitro`, `sentryNitro()`, `@sentry/solidstart` (SolidStart 2) and `@sentry/tanstackstart-react` only with a user `sourcemap: true`.
- Impact: frames have paths such as `/server/api/x.ts:11:10` that exist nowhere, context lines are missing, and the debug ID match is not tested.
- Evidence: [A13], [B1], [C14], research 22.
- Verify first: open check 2 (one probe covers all SDKs).
- Related: I10, I11.
- Fix lives in: each Nitro SDK (`@sentry/nuxt`, `@sentry/nitro`, `server-utils`, `@sentry/solidstart`, `@sentry/tanstackstart-react`). Set `vercel.functions.shouldAddSourcemapSupport: false`, or document `'hidden'` for Vercel. One entry for more than one package, because the "done" state is the same.

### P1-4. I6: `sentryVitePlugin` leaves `nitro.options.sourcemap` unset, so SSR maps stop at the Vite service file

- Affected: `sentryVitePlugin` from `@sentry/node/vite` and hosts that use it. Nitro 3 rc, plugin mode and CLI mode with the `vite` builder, Vite 8 (Vite 7 probable), all presets. Only apps with a Vite service.
- Impact: SSR frames point into `node_modules/.nitro/vite/services/ssr/index.js`, not `src/`, and are probably not in-app.
- Evidence: [A1].
- Related: I1, I8.
- Fix lives in: `server-utils` (`sentryNitroVitePlugins` sets `nitro.options.sourcemap` to `'hidden'` when the user did not set it).

### P1-5. I29: bundled runtime channel injection warns on every start on Node older than 24.13

- Affected: `sentryNitro()` with `sentry.server.config.*`, `@sentry/nitro`, and any Nitro 3 app that calls `Sentry.init` from bundled code. Node 20, 22, and 24 before 24.13. `node-server` and `vercel`. Not Nuxt, which keeps the package external.
- Impact: a warning on each start tells the user that the deploy is broken. It is mostly false, but traced externals do lose runtime instrumentation.
- Place: noise alone is P2. P1, because the warning is on by default on Node 22 LTS ("Trust is #1") and part of it is real missing data.
- Evidence: [A7].
- Related: I24.
- Fix lives in: `@sentry/nitro` and `server-utils` (keep `@sentry/server-runtime-injection` external with `traceDeps`, as `@sentry/nuxt` does).

### P1-6. I18: `@sentry/nitro` deletes server maps when the upload failed

- Affected: `@sentry/nitro`, and `@sentry/solidstart` (SolidStart 2) through `setupSentryNitroModule`. Nitro 3, all modes.
- Impact: after a network or auth error, the maps are gone, so the user cannot upload them by hand, and frames of that release stay unmapped. The default glob also deletes maps of traced packages in `<serverDir>/node_modules`.
- Evidence: [A9].
- Related: I20.
- Fix lives in: `@sentry/nitro` (use the guard and the `node_modules` ignore that `server-utils/src/nitro/sourceMaps.ts` already has).

### P1-7. I21: `@sentry/nitro` ignores `release.inject`, `bundleSizeOptimizations` and `moduleMetadata`

- Affected: `@sentry/nitro`, and `@sentry/solidstart` (SolidStart 2) through `setupSentryNitroModule`. All modes.
- Impact: documented options do nothing, and nothing warns. Events have no release unless `Sentry.init` or an environment variable sets it.
- Evidence: [A11].
- Fix lives in: `@sentry/nitro` (run the bundler plugin in Nitro's build, for example in `buildPlugins`).

### P1-8. I33: Nuxt, the Sentry Rollup plugin also uploads the prerender bundle

- Affected: `@sentry/nuxt`, Nuxt 4 + Nitro 2, Nuxt 4 + Nitro 3, Nuxt 5 + Nitro 3, all presets, apps with at least one prerendered route. The root cause is the Rollup plugin of `@sentry/bundler-plugins`, which has no prerender guard.
- Impact: longer builds and uploads of code that never runs in production. Release steps run two times, the first before the final bundle exists. With `release.deploy`, Sentry can record two deploys.
- Evidence: [B5].
- Verify first: open check 7 (do the other plugins of `@sentry/nuxt` also reach the prerender child?).
- Related: I32.
- Fix lives in: `@sentry/nuxt` (remove the plugin from the child config in `prerender:config`; the SDK already uses that hook).

### P1-9. I30: Nuxt on Cloudflare, orchestrion is skipped when Nitro gets the preset from the environment

- Affected: `@sentry/nuxt`, both Nitro majors, Cloudflare presets set through `NITRO_PRESET` or provider detection (for example Workers Builds).
- Impact: no build-time instrumentation for database and cache drivers. With both config files, workerd gets the Node `diagnostics_channel` module instead of the Cloudflare facade.
- Evidence: [B8].
- Verify first: open check 9.
- Fix lives in: `@sentry/nuxt` (check again in `nitro:init`, as `addServerConfigPlugin` does).

### P1-10. I23: server init in a Nitro runtime plugin runs after bundled libraries, externals and global middleware

- Affected: `sentryNitro()`, `@sentry/nuxt` (default inject mode, both Nitro majors), `@sentry/solidstart` (SolidStart 2), `@sentry/tanstackstart-react`. Node presets.
- Impact: errors while middleware or library modules load are not captured. OpenTelemetry-only integrations and static ESM externals get no spans, and nothing warns. The gap is small today, because build-time orchestrion covers the bundled drivers.
- Evidence: [A14], [B11], [C12], research 21, 22, 25.
- Related: I36.
- Fix lives in: each SDK, or a shared dynamic entry wrapper (`await import()` plus re-exports), which works on Node, Vercel and workerd. Where shared code lives is for the architecture follow-up effort.

### P1-11. I25: Nuxt, deprecated `experimental_dynamic-import` drops the entry exports on Nitro 3

- Affected: `@sentry/nuxt` on Nitro 3, presets whose entry exports a handler (`vercel`, `cloudflare-module`). Users of `autoInjectServerSentry: 'experimental_dynamic-import'`.
- Impact: the function has no usable handler, so every request fails.
- Place: an exception to the P2 cap for deprecated options, because it breaks every request. `sdk-rules.md` says that the break must show at build time, not at run time.
- Evidence: [B6].
- Verify first: open check 9.
- Fix lives in: `@sentry/nuxt` (fail the build, or fall back with a warning, when this mode runs on Nitro 3). No repair of the deprecated mode is necessary.

### P1-12. I35: kept client maps publish server function source

- Affected: `@sentry/tanstackstart-react` and `@sentry/solidstart` (SolidStart 1) with `sourcemaps.delete: false` or a user `build.sourcemap: true`. The default deletes client maps.
- Impact: `.output/public` maps hold server function text in `sourcesContent`.
- Evidence: [C15].
- Fix lives in: `@sentry/tanstackstart-react`, `@sentry/solidstart`, and the docs (document it next to `sourcemaps.delete`, and warn when maps stay in a public dir).

## P2

### P2-1. I4: SolidStart 1, server debug IDs and uploads belong to `.vinxi/build`, not to the final Nitro output

- Affected: `@sentry/solidstart` `withSentry`, SolidStart 1 (vinxi 0.5, nitropack 2), all presets, default options. Includes the SolidStart 1 part of I5 (Wrangler bundles again on `cloudflare-module`).
- Impact: server stack traces never resolve to source, and the final maps ship in `.output/server` with a `sourceMappingURL`.
- Place: P0 harm, capped at P2 because SolidStart 1 is in maintenance. The fix is large.
- Evidence: [C3], [B4].
- Fix lives in: `@sentry/solidstart` (the `withSentry` Nitro module injects debug IDs and uploads `.output/server` in `compiled`, and chains the final map to the router maps).

### P2-2. I27: Nuxt + Nitro 3 on Cloudflare, the Worker wrapper reads the entry before the preset replaces it

- Affected: `@sentry/nuxt`, Nitro 3, `cloudflare-module`, apps where Nitro detects a `server.*` entry file.
- Impact: `withSentry` does not wrap the Worker, so the SDK never starts, and nothing warns.
- Evidence: [B12].
- Verify first: open check 9.
- Fix lives in: `@sentry/nuxt` (read the entry after `build:before`, and warn when nothing matches).

### P2-3. I11 (merges I12, I13): Nuxt on Nitro 3 reads and writes the wrong server source map settings

- Affected: `@sentry/nuxt` on Nitro 3 (Nuxt 4 with `nitro`, Nuxt 5), embedded and plugin mode, all presets.
- Impact: the SDK reads and writes only the Nitro 2 `sourceMap` key, so `sourcemap.server: 'hidden'` gives linked maps, `sourcemaps.delete: true` leaves a `sourceMappingURL` to a deleted file, and each build prints a false "conflicting settings" warning (I11). The Nuxt 5 validation plugin checks the client side, not the server side (I12). User overrides in `nitro.rolldownConfig` are invisible to the SDK, so it can delete maps that the user asked for, and a user `sourcemapExcludeSources: true` removes context lines (I13).
- Evidence: [B2], [B9], [B10], [B14].
- Verify first: open check 9 (I12, I13).
- Related: I10, I17.
- Fix lives in: `@sentry/nuxt`.

### P2-4. I3: steps in Nitro `compiled` miss the vercel `.func` copies

- Affected: `@sentry/nitro` (and so SolidStart 2) and `sentryNitro()`: no debug IDs and no map deletion in the copies. `@sentry/nuxt` on Nitro 3: map deletion only. Nitro 3, `vercel`, all modes, with `functionRules`, matched ISR routes or the cron function.
- Impact: errors from the copied functions arrive without `debug_meta` and stay unmapped, and the copies ship non-public maps.
- Evidence: [A3], [B13], [C2].
- Verify first: a real Vercel deploy (open check 2), and open check 10 for SolidStart 2.
- Related: I2.
- Fix lives in: `@sentry/nitro`, `server-utils` and `@sentry/nuxt`. One entry for more than one package, because the "done" state is the same: the `.func` copies match `__server.func`.

### P2-5. I14: SolidStart 2, the SDK ignores `sourcemap` in `nitro({...})` and `nitro.config.ts`

- Affected: `@sentry/solidstart`, SolidStart 2 + `nitro/vite`, all presets.
- Impact: the SDK deletes maps that the user asked for, overrides a user `false`, and lets a user `true` through to I9.
- Evidence: [C4].
- Related: I9, I15.
- Fix lives in: `@sentry/solidstart` (decide in a Nitro module from the merged config layers, as TanStack Start does).

### P2-6. I9: SolidStart 2, Nitro `sourcemap: true` gives double-mapped server maps

- Affected: `@sentry/solidstart`, SolidStart 2 + `nitro/vite` on `3.0.261211-rc`, with a Nitro `sourcemap: true`.
- Impact: vite-plugin-solid applies the service map a second time, so server frames map to wrong positions or do not map. The SDK default `'hidden'` avoids it.
- Evidence: [C7], research 24.
- Related: I14, I8.
- Fix lives in: `@sentry/solidstart` (the strip plugin of research 24, or document `'hidden'`), plus an upstream report to vite-plugin-solid.

### P2-7. I8: no service map join on Nitro older than `3.0.261211-rc`

- Affected: `@sentry/solidstart` on SolidStart 2 with Nitro 3 betas and `3.0.261103-rc` or older. `sentryVitePlugin` users with a Vite service on the same versions (code-read).
- Impact: SolidStart 2 server frames stop at the service file on these Nitro versions.
- Place: capped. Old Nitro versions in the `@sentry/nitro` peer range (the E2E app pins one).
- Evidence: [C6], [C8].
- Related: I6, I9.
- Fix lives in: `@sentry/nitro` or `server-utils`. Move `makeComposeNitroServiceSourceMapsPlugin` from `@sentry/tanstackstart-react` there, active only when Nitro has no `nitro:service-sourcemap`. Remove it when the Nitro peer floor is `3.0.261211-rc` or higher.

### P2-8. I16: no `sourcesContent` with the `rollup` builder and with Vite 7

- Affected: `@sentry/nitro`, `sentryNitro()`, `sentryVitePlugin`. Nitro 3, CLI mode with `builder: 'rollup'`, plugin mode with Vite 7, all presets. Not Nuxt, SolidStart 2 or TanStack Start, which need Vite 8.
- Impact: Sentry shows the original file and line, but no source context.
- Evidence: [A8].
- Fix lives in: `@sentry/nitro` and `server-utils` (set `sourcemapExcludeSources: false` in `build:config`).

### P2-9. I36: no Sentry setup for Nitro on `cloudflare-module` (feature request)

- Affected: `@sentry/nitro` and `sentryNitro()`, Nitro 3, `cloudflare-module`.
- Impact: a Nitro app on Cloudflare has no documented Sentry path. Adding the Node module breaks the build (`unenv` missing). The break is loud and at build time, which `sdk-rules.md` accepts.
- Evidence: [A16], research 25.
- Related: I23.
- Fix lives in: `@sentry/nitro`.

### P2-10. I22: `@sentry/nitro` uses the deprecated `rollup:before` hook on Nitro 3

- Affected: `@sentry/nitro` with the `rolldown` or `rollup` builder, Nitro 3 rc. Also `onNitroBundlerConfig` in `server-utils` on a `-beta` Nitro 3, which falls back to `rollup:before`.
- Impact: a deprecation warning on every build. Dependency instrumentation stops without an error when Nitro removes the shim.
- Evidence: [A12].
- Fix lives in: `@sentry/nitro` (use `onNitroBundlerConfig` from `server-utils`).

### P2-11. I19: `sourcemaps.rewriteSources` has no effect in the Nitro modules

- Affected: `@sentry/nitro`, `@sentry/solidstart` (SolidStart 2), `sentryNitro()`. All modes.
- Impact: a user hook is ignored without a warning, and uploaded `sources` keep Nitro's relative paths, such as `../../server/api/foo.ts`.
- Evidence: [A10].
- Fix lives in: the direct upload path of `@sentry/bundler-plugins` core, so that one change covers both Nitro modules.

### P2-12. I20: the server upload scans traced `.output/server/node_modules`

- Affected: the direct upload of `serverDir` (`@sentry/nitro`, `sentryNitro()`), the Vite plugin upload (`@sentry/tanstackstart-react`, SolidStart 2), and `@sentry/nuxt` on Nitro 2. Presets that trace packages (`node-server`, `vercel`).
- Impact: slower builds and noisy logs (92 "Could not determine debug ID" lines in the TanStack probe). The build reads, and maybe uploads, third-party files.
- Evidence: [A17], [C10].
- Verify first: open check 4.
- Related: I18.
- Fix lives in: the upload callers (`@sentry/nitro`, `server-utils`, `@sentry/tanstackstart-react`, `@sentry/solidstart`, `@sentry/nuxt`).

### P2-13. I26: Nuxt, deprecated `top-level-import` edits `index.mjs` after the map upload

- Affected: `@sentry/nuxt`, both Nitro majors, mainly `node-server` and `vercel`. Users of `autoInjectServerSentry: 'top-level-import'`.
- Impact: frames in `index.mjs` map one or two lines off, and copied Vercel functions start without the SDK.
- Evidence: [B7].
- Verify first: open check 9.
- Fix lives in: `@sentry/nuxt`.

## P3

### P3-1. I37: SolidStart 2, no server setup without `nitro/vite`

- Affected: `@sentry/solidstart`, SolidStart 2 apps without `nitro/vite`.
- Impact: no server init and no server map step, and nothing warns.
- Evidence: [C17].
- Verify first: open check 12.
- Fix lives in: `@sentry/solidstart` (warn when the plugin finds no Nitro, and document that `nitro/vite` is required).

### P3-2. I15: TanStack Start reads the internal `nitro.options._c12`

- Affected: `@sentry/tanstackstart-react` with `nitro/vite`.
- Impact: none today. If Nitro renames `_c12`, server maps stop without a warning.
- Evidence: [C9].
- Related: I14.
- Fix lives in: `@sentry/tanstackstart-react` (warn when `_c12` is missing, and ask Nitro for a public way to read the user value).

### P3-3. I34: `nitro dev` errors have no in-app frames

- Affected: `@sentry/nitro` and `sentryNitro()`, CLI mode dev, Nitro 3. Not plugin-mode dev and not `nuxi dev`.
- Impact: dev issues show bundle lines under `node_modules/.nitro/dev`.
- Evidence: [A15], research 15.
- Verify first: open check 11.
- Fix lives in: `@sentry/nitro` and `server-utils`.

### P3-4. I31: TanStack Start, the server output has two copies of `@sentry/core`

- Affected: `@sentry/tanstackstart-react` with `nitro/vite`.
- Impact: a larger server bundle. Future module-level state would not be shared. No functional break was found.
- Evidence: [C11].
- Related: I24.
- Fix lives in: `@sentry/tanstackstart-react` (keep the resolved id external in the service build, or import from a subpath that nf3 keeps external).

## Shared fixes

Input for the follow-up architecture effort. This section maps the cross-cutting patterns of [17](17-sdk-audit.md#cross-cutting-patterns) to the entries above. It does not decide where shared code lives.

- **Each SDK sets server source maps for its own setup.** No shared code knows the Nitro major, the builder, or where the user put the value: I6, I10, I11, I14, I15, I16, I17.
- **Debug ID injection runs in an intermediate build.** I1, I2, I4. TanStack Start has the service exclusion (`isNitroService`).
- **Work in a Nitro `compiled` or Nuxt `close` hook runs outside the bundler and after the preset copies.** I3, I18, I19, I20, I21, I26.
- **The prerender build is a second Nitro instance with the same modules.** I32, I33. `@sentry/nuxt` has the runtime guard.
- **Nitro 3 bundles `@sentry/*`, and runtime plugins run late.** I23, I24, I29, I31, I36. The dynamic entry wrapper (research 21, 22, 25) is the proven way to run init first.
- **A fix exists in one package but not in its siblings.** I1 (`isNitroService`), I8 (service map join), I18 (upload-failure guard), I22 (`onNitroBundlerConfig`), I29 (`traceDeps`), I32 (prerender guard).

## Ranking rules (round 1)

The user accepted all six proposals of round 1. The user also asked to use `REVIEW-RULES.md` and the `sdk-pr-review` skill (`sdk-rules.md`, severity scale) as a guide for importance.

1. **Unit.** One entry = one fix: merge candidates only when one change in one package closes all of them. Related entries get a "Related:" line. Reason: an issue needs one clear "done" state. A root-cause entry spans many packages and never closes.
2. **Shape.** Tiers P0 to P3, with an order in each tier. Reason: a strict order over about 30 items gives false precision.
3. **Criteria, in order.**
   1. Harm. From high to low: the SDK breaks the app, the build or requests; data leak (server source made public, build-time events sent to the production project); wrong data (wrong lines, wrong file); missing data (unmapped frames, no spans); noise (false warnings, slow builds). This follows the `h` and `m` severity of `sdk-pr-review` and the rules "The SDK does not break the app" and "Trust is #1" in `sdk-rules.md`.
   2. Reach. Default setup of a supported stack, then an opt-in option, then a deprecated option or a maintenance-only stack.
   3. Silence. No warning is worse than a visible error.
4. **Confidence.** Low confidence does not lower the rank. Rank by the impact if the claim is true, and add a "Verify first:" line with the open check. Reason: a demotion hides items such as I17.
5. **Maintenance and deprecated scope.** Keep them, but cap them at P2 (SolidStart 1, deprecated Nuxt inject modes, Nitro 3 betas and old rc versions). I25 gets its own discussion. Reason: real, but effort goes to current stacks first.
6. **Entry format.** Title, tier and place, affected (SDK, stack, mode, preset), impact, evidence links into 17a, 17b or 17c, "Verify first:" (if any), "Related:", and "Fix lives in:" (a package name, not a design). Reason: enough to open an issue; "Fix lives in" shows where one shared fix closes several entries.

## Tier definitions (round 2, accepted)

- P0: the SDK breaks the app, the build or requests; or leaks data; or sends wrong data. Default setup of a supported stack.
- P1: missing data in a default setup, or P0 harm in a common opt-in setup.
- P2: missing data in an opt-in setup, noise, and every item of a maintenance stack or a deprecated option (cap of rule 5).
- P3: docs, opportunities and internal items.

## Decision log


### Round 2: debug IDs

- **I1**: keep, P0 #1. Merges I7. Wrong lines in the default SolidStart 2 setup and for every `sentryVitePlugin` app with a Vite service; no warning. Fix lives in `@sentry/bundler-plugins` (Vite plugin skips Nitro service environments; move `isNitroService` out of `@sentry/tanstackstart-react`). Verify first: open check 1.
- **I7**: merged into I1. C5 says the fix is the same as C1: when the plugin skips the service environments, it does not delete their maps.
- **I2**: keep, P0 #2. Merges I38 as a note. Stale debug ID wins at runtime in the default SolidStart 2 setup, and each build uploads two times. Separate from I1, because the I1 fix leaves two injectors in the `nitro` environment. Fix lives in `@sentry/solidstart`. Related: I1.
- **I38**: merged into I2 as a note. Internal JSDoc, no user impact. C16 says fix the code first, then the comment.
- **I5**: keep, P0 #3. Wrong or minified Worker frames in the default Nuxt 4 (nitropack 2) Cloudflare setup; no warning. Verify first: open check 3. Fix lives in `@sentry/nuxt`. The SolidStart 1 part moves to I4.
- **I3**: keep, P2. Missing data only in opt-in Vercel configs (`functionRules`, ISR rules, cron). Exception to rule 1: one entry that lists `@sentry/nitro`, `server-utils` (`sentryNitro()`) and `@sentry/nuxt`, because the "done" state is the same (`.func` copies match `__server.func`).
- **I4**: keep, P2 #1. P0 harm without the cap (no server frame resolves), but SolidStart 1 is in maintenance and the fix is large. Includes the SolidStart 1 part of I5. Fix lives in `@sentry/solidstart` (`withSentry` Nitro module).

### Round 3: source map settings and chain

- **I10**: keep, P1 #1. Every Nuxt app: no client maps made or uploaded, a false "disabled" warning, and linked server maps with full source. Missing data in a default setup is P1; it is first in P1 because of its reach. Not P0, because the warning makes it visible. Fix lives in `@sentry/nuxt` (read the raw user value from the layer configs). Related: I17.
- **I17**: keep, P1 #2. Pre-mapped Vercel frames; the default case is Nuxt + Nitro 3 (opt-in). Verify first: open check 2. Same exception to rule 1 as I3: one entry that lists each Nitro SDK (set `vercel.functions.shouldAddSourcemapSupport: false`, or document `'hidden'`). Related: I10, I11.
- **I6**: keep, P1 #3. SSR frames stop at the Vite service file in the default `sentryVitePlugin` setup with a Vite service. Fix lives in `server-utils` (`sentryNitroVitePlugins`). Related: I1.
- **I11**: keep, P2. Merges I12 and I13. Frames still resolve; harm is linked (not public) maps and noise; Nuxt + Nitro 3 is opt-in or alpha. Fix lives in `@sentry/nuxt`. Related: I10.
- **I12**: merged into I11. Same package and same "done" state (Nuxt reads the Nitro 3 server settings correctly). Alone it is only a false warning.
- **I13**: merged into I11. Same reason as I12.
- **I14**: keep, P2. The SDK ignores a user setting, but frames still resolve. Fix lives in `@sentry/solidstart`. Related: I9, I15.
- **I8**: keep, P2 (capped: Nitro 3 betas and old rc versions). Fix lives in `@sentry/nitro` or `server-utils` (shared service map join). Separate from I9, because I9 also happens on the current rc, where the join is off.
- **I9**: keep, P2, below I14. Wrong data, but only with an uncommon user `sourcemap: true`, and the cause is upstream in vite-plugin-solid. Fix lives in `@sentry/solidstart`, plus an upstream report. Related: I14.
- **I16**: keep, P2. Missing context lines only with the `rollup` builder or Vite 7 plugin mode. Fix lives in `@sentry/nitro` and `server-utils`.
- **I15**: keep, P3. No harm today; a silent break only if Nitro renames `_c12`. Not dropped, because a silent loss of server maps is the worst failure when it happens. Fix lives in `@sentry/tanstackstart-react`.

### Round 4: upload timing, hooks and server init order

- **I24**: keep, P0 #4. The documented `--import` init path of `@sentry/nitro` cannot start from a `.output`-only deploy, and when it works the process has two `@sentry/core` copies. Last in P0, because the failure is loud. Verify first: open check 5. Fix lives in `@sentry/nitro`. Related: I31.
- **I25**: keep, P1 (exception to the P2 cap of rule 5), last in P1. Every Vercel request fails, and `sdk-rules.md` says the break must show at build time, not at run time. The cheap fix is to fail the build or fall back with a warning on Nitro 3; no repair of the deprecated mode. Verify first: open check 9. Fix lives in `@sentry/nuxt`.
- **I18**: keep, P1. Maps lost for a release after a failed upload in the default `@sentry/nitro` and SolidStart 2 setup. The fix exists in `server-utils`. Fix lives in `@sentry/nitro`.
- **I21**: keep, P1, after I18. Documented options do nothing, silently; events have no release unless the user or a CI variable sets it. Fix lives in `@sentry/nitro`.
- **I23**: keep, P1, before I25. Missing data in the default setup of every SDK, but a small gap today because orchestrion covers the bundled drivers. Exception to rule 1: one entry that lists each SDK; the dynamic entry wrapper is input for the architecture follow-up effort.
- **I27**: keep, P2. The SDK never starts on the Worker and nothing warns, but only in apps with a `server.*` entry on Nuxt + Nitro 3. Verify first: open check 9. Fix lives in `@sentry/nuxt`.
- **I22**: keep, P2, first of the three noise items. A silent future break, with a cheap fix (`onNitroBundlerConfig`). Fix lives in `@sentry/nitro`.
- **I19**: keep, P2, after I22. An ignored user option. Fix lives in the direct upload path of `@sentry/bundler-plugins` core, so one change covers both Nitro modules.
- **I20**: keep, P2, after I19. Noise and slower builds. Not merged into I18: I18 is about deletion, I20 is about the upload scan. Verify first: open check 4. Fix lives in the upload callers (`@sentry/nitro`, `server-utils`, `@sentry/tanstackstart-react`, `@sentry/solidstart`).
- **I26**: keep, P2, last (capped: deprecated option; smaller harm than I25). Fix lives in `@sentry/nuxt`.

### Round 5: dependency bundling, prerender and dev, docs

- **I32**: keep, P0 #1. Build-time events go into the production project (leak class, above the wrong-data class of I1, I2 and I5) for any app with a prerendered route; no warning; the Nuxt guard shows a cheap fix. Exception to rule 1: one entry that lists `server-utils`, `@sentry/tanstackstart-react` and maybe `@sentry/solidstart`. Verify first: open check 6.
- **I33**: keep, P1. Noise and slower builds in the default Nuxt setup with a prerendered route; wrong release data with `release.deploy`. Fix lives in `@sentry/nuxt` (`prerender:config`). Related: I32.
- **I28**: keep, P1, after I10. All library tracing is gone, silently, in the default Nitro Vite app. Fix lives in `@sentry/nitro`.
- **I29**: keep, P1 (above the P2 of a pure noise item). The warning is on by default on Node 22 LTS and tells users the deploy is broken ("Trust is #1"), and traced externals lose runtime instrumentation. Fix lives in `@sentry/nitro` and `server-utils` (`traceDeps`). Related: I24.
- **I30**: keep, P1, low. Missing data on the Workers Builds deploy path, where the preset comes from the environment. Verify first: open check 9. Fix lives in `@sentry/nuxt`.
- **I35**: keep, P1, last. Data leak (server function source in public maps), but only in an opt-in setup; cheap fix (docs plus a warning). Fix lives in `@sentry/tanstackstart-react` and `@sentry/solidstart`, plus docs.
- **I36**: keep, P2, as a feature request. The break is loud and at build time, which `sdk-rules.md` accepts. Fix lives in `@sentry/nitro`. Related: I23.
- **I37**: keep, P3 #1. A silent no-op in rare apps; a warning fixes it. Fix lives in `@sentry/solidstart`.
- **I34**: keep, P3. Dev-only opportunity. Fix lives in `@sentry/nitro` and `server-utils`.
- **I31**: keep, P3, last. No user-visible harm today. Fix lives in `@sentry/tanstackstart-react`. Related: I24.

No candidate was dropped. Four were merged (I7, I38, I12, I13).

### Round 6: final order

- **P0 order**: I32, I1, I2, I5, I24. I24 stays last: its harm class ("breaks the app") is above the leak class of I32, but its reach is smaller (only `.output`-only deploys that use `--import`). Silence is only the third criterion, so reach, not loudness, sets the place.
- **P1 order**: I10, I28, I17, I6, I29, I18, I21, I33, I30, I23, I25, I35. Round 4 and round 5 both put an item "last in P1" (I25 and I35). By harm (the first criterion), I25 (breaks every request) is above I35 (leak in an opt-in setup), so I35 is last.
- **P2 order**: I4, I27, I11, I3, I14, I9, I8, I16, I36, I22, I19, I20, I26. I27 is high because the SDK never starts and nothing warns. I11 is next because Nuxt 5 makes Nitro 3 the default.
- **P3 order**: I37, I15, I34, I31. Silent items first.
- **Shared fixes section**: added. Short input for the architecture follow-up effort; it decides nothing.
- **I20**: the "Fix lives in" line also names `@sentry/nuxt`, because the audit lists Nuxt on Nitro 2 as affected.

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
