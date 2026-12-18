# 17b: Audit of the `@sentry/nuxt` build side against the findings

Ticket: [17-sdk-audit](../issues/17-sdk-audit.md), part B. Parts A (`@sentry/nitro`, `@sentry/bundler-plugins`, `@sentry/server-runtime-injection`) and C (`@sentry/solidstart`, `@sentry/tanstackstart-react`) are in other files.

## Scope and method

- Code: `packages/nuxt/src` on `origin/develop` at `86407bb3eb`. The worktree HEAD is 10 commits behind. `git diff HEAD origin/develop -- packages/nuxt packages/nitro packages/bundler-plugins` changes only `src/client/*` (out of scope). So the line numbers below are the same on both. `$NUXT` = `packages/nuxt/src`.
- Findings: research 04, 06, 07, 08, 09, 10, 14, 15, 16, 21, 22, 23, 25.
- One new probe: `~/Documents/DEV/nitro-probes/audit17b/` (`README.md` there). Three copies of the `hooks-*` apps: Nuxt 4.7.1 + Nitro 2, Nuxt 4.7.1 + Nitro 3, Nuxt 5.0.0-alpha.0 + Nitro 3. A local module copies where the SDK reads and writes Nitro options, and adds a Rollup plugin in `nitro:config`, as the SDK does. The probe does not install `@sentry/nuxt`. "probe-verified" below means: the probe shows the input or output that the SDK code acts on. The SDK reaction itself is from code.
- Paths: `$P` = `~/Documents/DEV/nitro-probes`, `$NPM` = `$P/_sources/npm`, `$V3` = `$P/_sources/git/nitro-v3/src`, `$A` = `$P/audit17b`.

## Short answer

The SDK puts its server plugins in the right slots. Injection runs in `nitroConfig.rollupConfig.plugins`, upload runs in `writeBundle`, and map deletion runs in Nuxt `close`. All three work in all four Nuxt and Nitro combinations. The problems are elsewhere:

- The source map settings logic assumes a Nuxt config shape that Nuxt never produces, and it writes the Nitro 2 key only. So `'hidden'` does not reach Nitro 3, the SDK never hides or deletes server maps that it did not turn on itself, and Nitro 3 builds print a false warning.
- Nitro 3 on Vercel turns on runtime remapping by default (Nuxt server maps are on by default).
- The Sentry Rollup plugin also runs on the throwaway prerender bundle and uploads it.
- Nuxt 4 (Nitro 2) on `cloudflare-module` deploys a Wrangler re-bundle that the uploaded maps do not describe.
- The two deprecated inject modes break on Nitro 3.

## Candidate SDK implications

Ordered by severity, most severe first.

### B1. Nuxt + Nitro 3 on Vercel: default server maps turn on Vercel runtime remapping

- Type: risk
- Affected: Nitro 3 (Nuxt 5 default, Nuxt 4 with `nitro` installed), all modes, preset `vercel`. Default config (no `sourcemap` setting).
- Evidence:
  - Nuxt resolves `sourcemap.server` to `true` by default (B3). Nuxt maps it to Nitro 3 as `sourcemap: !!server` (`$NPM/_nuxt_nitro-v3-server_4.7.1/package/dist/index.mjs:3836`, `$NPM/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:3091`).
  - The SDK treats `true` as a user setting, so it keeps the maps and does not hide them (`$NUXT/vite/sourceMaps.ts:392-394`, `$NUXT/vite/sourceMaps.ts:76-77`).
  - Probe `$A/nuxt4-nitro3/outputs/hidden-vercel/`: `vc-config.json` has `"shouldAddSourcemapSupport": true`, and `index-tail.txt` ends with `//# sourceMappingURL=index.mjs.map`.
  - Research 22 F1, F2: with this flag, the launcher adds `--enable-source-maps`, and `Error.stack` holds `/server/...` frames that exist nowhere. Research 22 F3: `vercel.functions.shouldAddSourcemapSupport: false` turns it off and keeps the maps.
- User impact: server errors on Vercel arrive with pre-mapped frames such as `/server/api/x.ts:11:10`. Context lines are missing, and the frames do not name the deployed file that the uploaded maps and debug IDs belong to. Whether Sentry still resolves them is not tested (research 22 open questions).
- Confidence: probe-verified for the build output. The runtime effect is from the standalone probe of research 22, not with Nuxt or the SDK.
- Fix hint: when the SDK uploads server maps on Nitro 3 + `vercel`, set `nitro.vercel.functions.shouldAddSourcemapSupport` to `false` unless the user set it, or emit `'hidden'` maps (B2), which have no comment for Node to follow.

### B2. Nuxt + Nitro 3: `sourcemap.server: 'hidden'` gives linked server maps

- Type: bug
- Affected: Nitro 3 (Nuxt 4 with `nitro`, Nuxt 5), embedded and plugin mode, all presets. Users who set `sourcemap.server: 'hidden'`, and users of `sourcemaps.delete: true`.
- Evidence:
  - Nuxt maps `sourcemap.server` to Nitro 3 as `!!server`, so `'hidden'` becomes `true` (research 10 F6). Probe `$A/*/outputs/hidden-prerender/audit.jsonl`: with `'hidden'` set in `modules:done`, `nitro:config` sees `sourceMap: "hidden"` on Nitro 2, and `sourceMap: null, sourcemap: true` on Nitro 3 (Nuxt 4 and Nuxt 5). The final `renderStart` gets `sourcemap: "hidden"` on Nitro 2 and `true` on Nitro 3. `index-head.txt`: Nitro 3 `index.mjs` ends with `//# sourceMappingURL=index.mjs.map`, Nitro 2 has no comment.
  - The SDK writes only the Nitro 2 key: `applyNitroSourceMapSettings` sets `nitroConfig.sourceMap = 'hidden'` for `sourcemaps.delete: true` (`$NUXT/vite/sourceMapDeletion.ts:49-51`). On Nitro 3 this changes nothing (research 09 finding 4).
  - The server Rollup plugin gets `sdkDeleteSourceMaps: false` (`$NUXT/vite/sourceMapDeletion.ts:157-171`), so it also keeps a visible setting visible.
  - Nitro 3 passes `'hidden'` through to the bundler (research 04 F2), and `-sourcemap-hidden` variants map correctly (research 14).
- User impact: deployed server files point to their maps although the user asked for hidden maps. With `sourcemaps.delete: true`, the SDK deletes the maps in Nuxt `close`, and every server chunk keeps a `sourceMappingURL` to a missing file. On Vercel the remapping flag stays on (B1).
- Confidence: probe-verified (Nuxt side), code-read (SDK side).
- Fix hint: on Nitro 3, set `nitroConfig.sourcemap = 'hidden'` in `nitro:config` when the resolved side is `'hidden'`, and read `nitroConfig.sourcemap` as well as `sourceMap`.

### B3. Nuxt: the SDK's "source maps not set" path never runs

- Type: bug
- Affected: all Nuxt versions (3, 4, 5), both Nitro majors, all modes and presets.
- Evidence:
  - Nuxt resolves `sourcemap` to `{ server: true, client: dev }`, with user values spread on top (`$NPM/_nuxt_schema_4.7.1/package/dist/index.mjs:240-250`, `$NPM/nuxt_5.0.0-alpha.0/package/dist/config.mjs:571-578`, research 10 F6). Probe `$A/*/outputs/default-noprerender/audit.jsonl`: with no user setting, `modules:done` sees `{"server":true,"client":false}` in all three variants.
  - `changeNuxtSourceMapSettings` turns on `'hidden'` and schedules deletion only for `undefined` sides (`$NUXT/vite/sourceMaps.ts:365-371`, `:381-387`, `:395-401`). A resolved Nuxt config has no `undefined` side, unless the user writes `server: undefined` on purpose. A top-level string such as `sourcemap: 'hidden'` resolves to the defaults too, so the `case 'hidden'` branch at `:360-364` cannot run.
  - The unit tests mock `sourcemap: { client: undefined, server: undefined }` (`packages/nuxt/test/vite/sourceMaps-nuxtHooks.test.ts:349`, `:635`, `:654`), a shape Nuxt never gives.
- User impact:
  - Server: the SDK treats Nuxt's default `true` as a user choice. Server maps stay visible and are never deleted. Because the SDK also sets `sourcemapMinify: false` and `sourcemapExcludeSources: false` (`$NUXT/vite/sourceMaps.ts:447-450`), the shipped maps hold the full source code. On Nitro 3 + Vercel this leads to B1.
  - Client: the default `false` counts as "explicitly disabled". Every production build prints `[Sentry] Source map generation (\`sourcemap.client\`) is disabled in your Vite configuration.` (`$NUXT/vite/sourceMapSettings.ts:72-81`). No client maps are made or uploaded until the user sets `sourcemap.client`. The design comment at `$NUXT/vite/sourceMaps.ts:321-334` describes another behavior ("users did not set source maps generation: we enable 'hidden'").
- Confidence: probe-verified (Nuxt side), code-read (SDK side).
- Fix hint: read the raw user value from the layer configs (as `$NUXT/vite/tracingChannel.ts:20-28` does for `tracingChannel`), not the resolved `nuxt.options.sourcemap`.

### B4. Nuxt + Nitro 2 on `cloudflare-module`: uploaded maps do not describe the deployed Worker

- Type: risk
- Affected: Nitro 2 (Nuxt 4 default, Nuxt 5 with `nitropack`), embedded mode, preset `cloudflare-module` with the default Wrangler bundling.
- Evidence:
  - Nitro 2 writes no `no_bundle`, so `wrangler deploy` bundles `.output/server/index.mjs` again with esbuild (research 06 F13). Research 14 finding 6 (probe): the Wrangler output `index.js` drops every `//# debugId=` comment, and the maps in `.output/server` describe chunks that do not deploy.
  - The SDK uploads `.output/server` in `writeBundle` of its Rollup plugin (`$NUXT/vite/sourceMaps.ts:158-166`, `packages/bundler-plugins/src/rollup/index.ts:245-283`). It sets no Wrangler option (no `no_bundle` or `wrangler` match in `$NUXT`).
  - The injected `_sentryDebugIds` snippets survive as code, but they all end up in one `index.js`. The SDK maps one file name to one debug ID (`packages/core/src/utils/debug-ids.ts:73-80`), so all frames of the Worker get the ID of one Nitro chunk.
  - Nitro 2 `cloudflare-module` minifies (research 09 finding 7), so maps matter more here.
- User impact: Worker errors show minified frames, or frames mapped through the map of the wrong chunk.
- Confidence: code-read, plus the standalone probe of research 14 (native debug IDs, no SDK snippet).
- Fix hint: set `no_bundle: true` through Nitro's Wrangler config, or warn. Needs a probe with the real snippet.

### B5. Nuxt: the Sentry Rollup plugin also uploads the prerender bundle

- Type: bug
- Affected: Nuxt 4 + Nitro 2, Nuxt 4 + Nitro 3, Nuxt 5 + Nitro 3. All presets. Apps with at least one prerendered route (`routeRules` with `prerender: true`, `nitro.prerender.routes`, `nuxt generate`).
- Evidence:
  - Nitro builds the prerenderer from `nitro.options._config` (`$V3/prerender/prerender.ts:63-79`, v2 `src/core/prerender/prerender.ts:66-74`). `_config` is the config object that Nuxt passes to `createNitro` after `nitro:config` (`$V3/config/loader.ts:188`).
  - Probe `$A/*/outputs/hidden-prerender/audit.jsonl`: in all three variants, the child Nitro instance lists the plugin added in `nitro:config`, and that plugin runs `renderStart` and `writeBundle` for `.nuxt/prerender` before it runs them for `.output/server`.
  - The SDK adds `sentryRollupPlugin` in `nitro:config` (`$NUXT/vite/sourceMaps.ts:160-166`). Its `writeBundle` creates the release and uploads everything under `outputOptions.dir` (`packages/bundler-plugins/src/rollup/index.ts:245-271`). It has no prerender guard. The SDK guards only its Nitro `close` hooks (`$NUXT/vite/addServerConfig.ts:189`).
  - Research 16 F5: no prerender file ships, so no prerender map needs an upload.
- User impact: longer builds and extra artifact bundles from code that never runs in production. Release steps (`create`, `finalize`, `setCommits`, `deploy`) run twice, and the first run comes before the final server bundle exists. With `release.deploy` set, Sentry can record two deploys.
- Confidence: probe-verified (plugin reach), code-read (upload).
- Fix hint: remove the plugin from the child config in `prerender:config` (the SDK already uses this hook in `$NUXT/vite/cloudflare.ts:58-60`), or skip work when `outputOptions.dir` is not `nitro.options.output.serverDir`.

### B6. Deprecated `experimental_dynamic-import` drops the entry exports on Nitro 3

- Type: bug
- Affected: Nitro 3 (Nuxt 4 with `nitro`, Nuxt 5), all modes, presets whose entry exports a handler (`vercel`, `cloudflare-module`). Users of `autoInjectServerSentry: 'experimental_dynamic-import'`.
- Evidence:
  - The wrapper reads `moduleInfo.exportedBindings` to build its re-exports (`$NUXT/vite/addServerConfig.ts:332-349`). Rolldown's `ModuleInfo` has `exports`, not `exportedBindings` (`$NPM/rolldown_1.5.1/package/dist/shared/define-config-B7OhCYvl.d.mts:11-72`). So the wrapper exports nothing.
  - With Rollup, `default` is in the default wrap list and gets wrapped as a function that calls `res.default.call(...)` (`$NUXT/vite/utils.ts:203-225`, `$NUXT/module.ts:42-46`). The Nitro 3 `vercel.web` entry exports an object `{ fetch }` (`$V3/presets/vercel/runtime/vercel.web.ts:13`).
  - The wrapper calls `import(entry)` without `await` (`$NUXT/vite/addServerConfig.ts:375-381`). Research 21 F6 and 22 F6 show the working form, `await import()` plus re-exports.
- User impact: on Vercel the function has no usable handler, and requests fail. `node-server` still works, because its entry needs no export.
- Confidence: code-read only.
- Fix hint: use `moduleInfo.exports` on Rolldown and `await import()`, or remove the deprecated mode and offer the research 21 F6 wrapper.

### B7. Deprecated `top-level-import` edits `index.mjs` after the map upload

- Type: bug
- Affected: both Nitro majors, all modes, mainly `node-server` and `vercel`. Users of `autoInjectServerSentry: 'top-level-import'`.
- Evidence:
  - `addSentryTopImport` prepends `import './sentry.server.config.mjs';` to the entry in a Nitro `close` hook (`$NUXT/vite/addServerConfig.ts:56-96`). The upload already ran in `writeBundle`.
  - Research 23 F3: Nitro `close` runs two times in Nuxt 5 + Nitro 3, the first time before `compiled`. So the import line is added two times. The `fs.readFile`/`fs.writeFile` callbacks are not awaited (`:76-86`), so the two runs can also race.
  - In Nitro 3 the entry chunk holds the middleware and plugin code (research 21 F1), so its frames matter.
  - In Nuxt 4, `close` comes after the preset `compiled` hook, so Vercel `.func` copies (research 06 F5) do not get the import.
- User impact: frames in `index.mjs` map one or two lines off. Copied Vercel functions start without the SDK.
- Confidence: code-read, plus the probe of research 23 for the double `close`.

### B8. Nuxt on Cloudflare: orchestrion is skipped when Nitro resolves the preset from the environment

- Type: bug
- Affected: both Nitro majors, Cloudflare presets set through `NITRO_PRESET` or Nitro's provider detection (for example Workers Builds), not in `nuxt.config`.
- Evidence: `setupOrchestrion` reads `nitroConfig.preset` in `nitro:config` (`$NUXT/vite/orchestrion.ts:49-53`). The SDK's own comment says that env-derived presets resolve only inside Nitro, and `addServerConfigPlugin` does a second check in `nitro:init` for this reason (`$NUXT/vite/addServerConfig.ts:141-142`, `:166-171`). `setupOrchestrion` has no such check.
- User impact: an app with only `sentry.cloudflare.config.ts` gets no build-time instrumentation (database and cache drivers). An app with both config files gets the Node `diagnostics_channel` module on workerd instead of the Cloudflare facade, so module-scope calls can lose their events.
- Confidence: code-read only.

### B9. Nuxt + Nitro 3: false "conflicting settings" warning on every production build

- Type: bug
- Affected: Nitro 3 (Nuxt 4 with `nitro`, Nuxt 5), all modes and presets, with source maps not disabled.
- Evidence: `validateNitroSourceMapSettings` compares `sourcemap.server` with `nitroConfig.sourceMap` (`$NUXT/vite/sourceMaps.ts:422-427`). On Nitro 3 that key is always `undefined` (probe `$A/*/outputs/*/audit.jsonl`, `"sourceMap":null`). `validateDifferentSourceMapSettings` then calls `console.warn` (`$NUXT/vite/sourceMapSettings.ts:37-41`), also without `debug`. A user `nitro.sourcemap` (the v3 key) is never read.
- User impact: every build prints "Source map generation settings are conflicting ... (`nitro.sourceMap: undefined`)". Users can stop trusting the SDK warnings.
- Confidence: probe-verified input, code-read warning.

### B10. Nuxt 5 plugin mode: the source map validation plugin checks the wrong side

- Type: bug
- Affected: Nuxt 5 + Nitro 3 (Vite environment API, one config for all environments).
- Evidence: `validateSourceMapsOptionsPlugin` picks the side from `viteConfig.build.ssr` in a `config` hook (`$NUXT/vite/sentryVitePlugin.ts:19-45`). With the environment API, the hook runs once for the whole config, which has no `build.ssr`, so the side is always `client`. Nuxt 5 sets the top-level `build.sourcemap` from `sourcemap.server` (`$NPM/_nuxt_vite-builder_5.0.0-alpha.0/package/dist/vite-DxqNZlVy.mjs:3600`).
- User impact: a false warning when `sourcemap.client` and `sourcemap.server` differ. The server side is never checked.
- Confidence: code-read only.

### B11. Nuxt server init runs after libraries, externals and global middleware

- Type: risk (with an opportunity)
- Affected: both Nitro majors, all modes, Node presets (`node-server`, `vercel`). Default inject mode.
- Evidence:
  - The SDK imports the server config from a Nitro runtime plugin and puts that plugin first in `nitroConfig.plugins` (`$NUXT/vite/addServerConfig.ts:120-151`).
  - Research 21 F1, F4 and the summary table: a runtime plugin module runs after all bundled ESM `_libs` chunks, all externals, and (v3) all global middleware module bodies. Its resolve hook never sees static ESM externals (F12).
  - Research 08 F6: presets can still put their plugins first in `build:before`. Nuxt 5 forwards `tracingChannel` to Nitro (`$NPM/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:2999`), and the SDK turns it on (`$NUXT/vite/tracingChannel.ts:35-41`). Then the `vercel` and `cloudflare-module` presets add their telemetry plugin in front (`$V3/presets/vercel/preset.ts:42`, `:133-138`; `$V3/presets/cloudflare/preset.ts:226-233`).
- User impact: errors thrown while middleware or library modules load are not captured. `@sentry/server-runtime-injection` cannot instrument externals that load statically (on Nitro 2 all dependencies outside the orchestrion list; on Nitro 3 the `traceDeps`). Build-time orchestrion covers the bundled and inlined drivers, so the gap is small today.
- Confidence: code-read for Nuxt. The order comes from the standalone probes of research 21, not with Nuxt or the SDK.
- Opportunity: the dynamic entry wrapper runs init before all dependency code on Node, Vercel and workerd (research 21 F6, 22 F6, 25). An SDK-owned init module in `polyfills` runs before every bundled library without top-level `await` (research 21 F10).

### B12. Nuxt + Nitro 3 + Cloudflare: the Worker wrapper reads the entry before the preset can replace it

- Type: risk
- Affected: Nitro 3, `cloudflare-module`, apps where Nitro detects a server entry (`server.*` in the server dir or root dir).
- Evidence: `setupCloudflareEntry` reads `nitro.options.entry` in `nitro:init` (`$NUXT/vite/cloudflare.ts:25`, `:51`). The Cloudflare preset replaces the entry with `#nitro/virtual/cloudflare-server-entry` in its `build:before` hook when a server entry exists (`$V3/presets/cloudflare/preset.ts:149-154`, `$V3/presets/cloudflare/entry-exports.ts`). Nitro detects the server entry by path (`$V3/config/resolvers/paths.ts:86-105`). Research 08 F7. The wrapper then matches no entry in `resolveId` or `transform` (`$NUXT/vite/cloudflare.ts:104-149`) and does not warn.
- User impact: `withSentry` does not wrap the Worker, so the SDK never starts on Cloudflare.
- Confidence: code-read only. Nuxt itself sets no `serverEntry` (no match in `@nuxt/nitro-server` 5 or `@nuxt/nitro-v3-server` 4.7.1), so only apps with such a file are affected.

### B13. Nuxt + Nitro 3 + Vercel: copied `.func` dirs keep server maps that the SDK deletes elsewhere

- Type: gap
- Affected: Nitro 3, `vercel`, apps with `functionRules` or scheduled tasks, when the SDK deletes server maps (`sourcemaps.delete: true` or `filesToDeleteAfterUpload`).
- Evidence: the deletion glob is `<serverDir>/**/*.map` (`$NUXT/vite/sourceMapDeletion.ts:33`). The preset copies `__server.func` into other `.func` dirs in `compiled`, before Nuxt `close` (research 06 F5, 07 F4).
- User impact: maps ship in the copied functions. They are not public, so the impact is low (function size only).
- Confidence: code-read only.

### B14. Nuxt + Nitro 3: user overrides in `nitro.rolldownConfig` are invisible to the SDK

- Type: gap
- Affected: Nitro 3, Rolldown builder (Nuxt 4 + `nitro` embedded) and plugin mode.
- Evidence: the SDK reads and writes only `rollupConfig.output` (`$NUXT/vite/sourceMapDeletion.ts:46`, `$NUXT/vite/sourceMaps.ts:431-447`). Nitro 3 merges `defu(rolldownConfig, rollupConfig, config)`, so `rolldownConfig` wins (`$V3/build/rolldown/config.ts:83-87`).
- User impact: a user `rolldownConfig.output.sourcemap` is not detected, so the SDK can delete maps the user wanted. A user `rolldownConfig.output.sourcemapExcludeSources: true` wins over the SDK, and Sentry shows no context lines.
- Confidence: code-read only.

## Checked, no problem

- Injection slot. The SDK adds its server plugins in `nitroConfig.rollupConfig.plugins` (`$NUXT/vite/sourceMaps.ts:120-167`, `$NUXT/vite/orchestrion.ts:63-67`). They reach the final server bundle in all four Nuxt and Nitro combinations, including the Nuxt 5 `nitro` environment (research 23 F1; probe `$A/nuxt5/outputs/hidden-prerender/audit.jsonl`, `writeBundle` with `env: "nitro"`).
- No debug IDs in the `ssr` service. The client Vite plugin uses `server: false` (`$NUXT/vite/sourceMaps.ts:104-105`), and `addVitePlugin` never reaches `nitro` (research 23 F2). So no stale snippet from research 14 finding 3.
- Upload in `writeBundle`, not `closeBundle`. It runs in all four combinations (research 07 F1, 23 F5).
- Map deletion in Nuxt `close` (`$NUXT/vite/sourceMaps.ts:191-195`). Nuxt `close` is final in all four combinations. The SDK does not use `build:done` or Nitro `close` for it (research 23 F3, F4).
- `sourcesContent`. `sourcemapExcludeSources: false` plus `sourcemapMinify: false` keep it on Nitro 2 (user `rollupConfig` wins), Nitro 3 Rolldown and Nuxt 5 with Vite 8 (research 04 F5, F7; 14 claim 1). The Vite 7 trap of research 04 F7 does not apply: `@nuxt/vite-builder` 4.7.1 and 5.0.0-alpha.0 require `vite ^8.4.0`.
- Nitro major detection. The SDK uses `resolveServerVariant` (`$NUXT/vite/utils.ts:24-27`), not the Nuxt major (research 10 F1, F3). Nuxt 5 + `nitropack` takes the Nitro 2 path (research 23 F7). Kit falls back to `nitro2` for hosts it cannot identify (Nuxt 3).
- Nitro 2 tree-shaking. The config file and the runtime flags template are in `moduleSideEffects` on Nitro 2 (`$NUXT/vite/addServerConfig.ts:132-138`; research 08 F12, 21 F13).
- Prerender runtime guard. The flags template sets the prerender flag from `import.meta.prerender` before the config import (`$NUXT/vite/utils.ts:280`, `$NUXT/vite/addServerConfig.ts:124`), and `init` returns early (`$NUXT/server/sdk.ts:35-39`). Research 16 F4: `import.meta.prerender` is `true` in the prerender bundle of both majors. The Cloudflare entry plugin reaches the child through `prerender:config` (`$NUXT/vite/cloudflare.ts:58-60`; research 16 F8). The probe shows one `nitro:init` per build, so the SDK's `nitro:init` work runs on the parent only.
- Output paths per preset and major. Deletion uses `nitro.options.output.serverDir` (`$NUXT/vite/sourceMaps.ts:172`), so it follows `__server.func` (v3) and `__fallback.func` (v2) (research 09 finding 7). Upload uses the bundler `dir`.
- Cloudflare wrapper exports. It re-exports all named exports and wraps `$DurableObject` (`$NUXT/vite/cloudflare.ts:81-99`), as research 25 requires.
- Map chain. Nuxt joins the Vite SSR maps itself in all variants (research 14 finding 4). The SDK changes no SSR chunk after Nuxt writes its map.
- Dev. The SDK adds no build plugin in dev (`$NUXT/vite/sourceMaps.ts:121`, `$NUXT/vite/orchestrion.ts:43-45`). `nuxi dev` forks with `execArgv: ["--enable-source-maps"]` (`@nuxt/cli` 4.2.0 `dist/dev-CvKB1MAV.mjs:89`, in `$A/nuxt4-nitro3/node_modules`), and Nuxt's Nitro `buildDir` is `.nuxt`, not `node_modules/.nitro` (probe: prerender output in `.nuxt/prerender`). So research 15 F2 and F3 do not hit Nuxt dev. Not run.
- `@sentry/server-runtime-injection` stays external on Nitro 3 only (`$NUXT/vite/utils.ts:258-266`). No Nuxt runtime plugin imports `@sentry/node`, so it is not pulled into Cloudflare builds.
- Nitro `close` runs two times in Nuxt 5 + Nitro 3 (research 23 F3). The default mode uses it only for the `--import` shim (`$NUXT/vite/addServerConfig.ts:187-211`), which writes the same file both times.

## Not checked

- `@nuxt/vite-server` (`$NUXT/vite/viteServer.ts`): out of scope on the map (Nitro-less).
- Whether a Sentry snippet survives the Nitro 2 Wrangler re-bundle and which debug ID wins (B4). Needs a probe with the real bundler plugin.
- Whether `nitro.options.rollupConfig.plugins` added in `nitro:init` (the public map deletion plugin, the deprecated wrapper) also reach the prerender child. The probe added a plugin in `nitro:config` only.
- Presets other than `node-server` and `vercel` in the probe. No `cloudflare-module` build was run.

## For other parts

- Part A (`@sentry/bundler-plugins`): the Rollup plugin has no prerender guard (B5). A fix there would cover all Nitro hosts. Also: the upload glob over `outputOptions.dir` includes `.output/server/node_modules` on Nitro 2; files without a debug ID are skipped, but each is read.
- Part A (`@sentry/nitro`, `@sentry/server-utils`): `onNitroBundlerConfig` treats only `3.x.y` and `-rc` as Nitro 3 (`packages/server-utils/src/nitro/module.ts:287-289`). On a `-beta` Nitro 3 it falls back to the deprecated `rollup:before`. Nuxt uses it only in the deprecated `top-level-import` mode.
- Part A and C: B1 (Vercel remap) and B4 (Nitro 2 + Wrangler) apply to every SDK on Nitro 3 + `vercel` or Nitro 2 + `cloudflare-module` (SolidStart 1 through vinxi). The open question of research 22 (does debug ID lookup still match pre-mapped frames) needs one probe for all SDKs.
- Runtime, not this part: frames in `_libs/*.mjs` have no `node_modules` in their path. The SDK's `sourcemapMinify: false` keeps their maps, so symbolicated frames point to `node_modules` sources. Without an upload they stay in-app.
