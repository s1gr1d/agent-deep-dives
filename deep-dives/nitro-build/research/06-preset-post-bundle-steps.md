# 06: What the node-server, vercel and cloudflare-module presets do after bundling

Ticket: [06-preset-post-bundle-steps](../issues/06-preset-post-bundle-steps.md)

## Sources

- Git clone `nitrojs/nitro` at `0008d73` (2026-12-16), `package.json` version `3.0.261211-rc`. Every v3 `src/` path below is in `/Users/sigridh/Documents/DEV/nitro-probes/_sources/git/nitro-v3/`.
- npm `nitro@3.0.261211-rc` in `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/`. I spot-checked `dist/_presets.mjs` against the clone. The Wrangler config (`:755-810`), the output rewrite plugin (`:882-900`), the `cloudflare-module` `compiled` hook (`:1086-1095`), the `node-server` preset (`:1716-1722`) and the Vercel function files (`:1983-2041`, `:2293-2307`) match. In `dist`, the symlink and copy code is inline, so line counts differ from the clone.
- Git clone `nitrojs/nitro-v2` at `ba32ed7` (2026-11-23) in `/Users/sigridh/Documents/DEV/nitro-probes/_sources/git/nitro-v2/`, and npm `nitropack@2.14.0` in `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/nitropack_2.14.0/package/`. I checked the v2 deltas below in `dist/` too.
- Wrangler (`cloudflare/workers-sdk` on GitHub, `main`), esbuild (`evanw/esbuild` at `f6058f8`) and `unjs/std-env` (`main`), read with `gh api` and `curl`. I did not install them.
- Docs: [Vercel Build Output API primitives](https://vercel.com/docs/build-output-api/primitives), [Wrangler configuration](https://developers.cloudflare.com/workers/wrangler/configuration/), [Workers source maps](https://developers.cloudflare.com/workers/observability/source-maps/).

## Answer in short

All three presets leave the bundled JS and `.map` files byte for byte as the bundler wrote them. No preset moves, renames or rewrites a server chunk after `write()`. The post-bundle steps run in the `compiled` hook and only add files. `node-server` has no post-step. `vercel` writes `config.json` and `.vc-config.json`, and creates extra function dirs as symlinks or full copies of `__server.func`. It can also delete files through `excludeFiles`. `cloudflare-module` writes `server/wrangler.json`, a redirect file in `<rootDir>/.wrangler/deploy/`, `package.json` and `package-lock.json`, and moves `_headers` and `_redirects` in the public dir. The only code rewrite is the Cloudflare `renderChunk` plugin, and it runs inside the bundler, before `write()`, with a chained map.

The real risk is a second bundler. Nitro v3 sets `no_bundle: true` in the generated `wrangler.json`, so Wrangler uploads the Nitro output as it is. Nitro v2 does not. With v2, `wrangler deploy` bundles `.output/server/index.mjs` again with esbuild by default. That second bundle changes the deployed code after any Sentry debug ID injection or map upload. Vercel adds one more risk: v3 sets `shouldAddSourcemapSupport: true` when `sourcemap` is on, which asks the Vercel launcher to remap stack traces at runtime.

## When the post-steps run

| Mode | Order after the bundle | Code |
|------|------------------------|------|
| CLI, rolldown | `build.write()`, `writeBuildInfo` (`nitro.json`), `compiled` | `src/build/rolldown/prod.ts:30-34,49` |
| CLI, rollup | `build.write()`, `writeBuildInfo`, `compiled` | `src/build/rollup/prod.ts:27-35,50` |
| Vite plugin | `builder.build(nitro env)`, `nitro.close()`, `compiled`, `compressPublicAssets`, `writeBuildInfo` | `src/build/vite/prod.ts:118-132` |
| v2 (rollup) | `build.write()`, write `nitro.json`, `compiled` | `nitropack dist/core/index.mjs:1696-1737` |

## Findings

### F1. Every preset post-step runs in `compiled`, after the bundler has written the server output

The rolldown and rollup builders call `compiled` after `build.write()` and `writeBuildInfo`. The Vite builder calls it after the `nitro` environment build returns and after `nitro.close()`. Then it compresses public assets and writes `nitro.json`. `compressPublicAssets` skips `.map` files.

Evidence: `src/build/rolldown/prod.ts:31,34,49`; `src/build/rollup/prod.ts:32,35,50`; `src/build/vite/prod.ts:118,122,125,127-132`; `src/utils/compress.ts:102`.

Sentry relevance: a bundler-plugin step (`writeBundle`, or `closeBundle` in Vite mode) sees the final server JS and maps but not the preset files. A step that needs the final layout (function dirs, `wrangler.json`) must hook `compiled` or run after the build process.

### F2. `node-server` has no post-bundle step

The preset sets only `entry`, `serveStatic` and the preview command. It has no `hooks`. The output is what core Nitro writes: `server/index.mjs`, chunks, maps, `nitro.json`, and the traced `server/node_modules` with a `package.json`. The dependency tracer runs in the externals plugin `buildEnd` hook, inside the bundle step (ticket 05).

Evidence: `src/presets/node/preset.ts:4-16`; `src/build/plugins/externals.ts:201-266`; dist `_presets.mjs:1716-1722`.

Sentry relevance: for `node-server`, the files on disk after the build are the files that run. A debug ID or map written at bundle time stays valid. The entry is `server/index.mjs`, so `node --import` setups point there.

### F3. `vercel` writes `config.json` and `__server.func/.vc-config.json`, and does not touch the JS

The `compiled` hook calls `generateFunctionFiles` and `generateImmutableManifest`. `generateFunctionFiles` writes `.vercel/output/config.json` (routes) and `.vc-config.json` in `output.serverDir` (`.vercel/output/functions/__server.func`). The function config has `handler: "index.mjs"`, `launcherType: "Nodejs"`, `shouldAddHelpers: false`, `supportsResponseStreaming: true`, the runtime from `build:before`, and the user `vercel.functions`. The handler is the bundled entry. Nitro writes no extra wrapper file.

Evidence: `src/presets/vercel/preset.ts:28-32,46-49`; `src/presets/vercel/build-output.ts:21-50`; `src/presets/vercel/function-runtime.ts:68-69`; dist `_presets.mjs:1983-1998`.

Sentry relevance: the server maps sit next to `index.mjs` in `__server.func` and deploy with the function. Upload globs must use `.vercel/output/functions/__server.func/**`, not `.output/server/**`.

### F4. `vercel` sets `shouldAddSourcemapSupport: true` when `sourcemap` is on

`baseFunctionConfig` adds `shouldAddSourcemapSupport: true` only if `nitro.options.sourcemap` is truthy. The Vercel docs say the flag "Enables source map support for stack traces at runtime". Nitro's default is `sourcemap: false`, so the flag appears only when the user or a Sentry integration turns maps on. The launcher code is not public, so I could not confirm how it remaps (for example `--enable-source-maps` or `source-map-support`). **Unverified at runtime.**

Evidence: `src/presets/vercel/build-output.ts:33`; `src/config/defaults.ts:79`; [Vercel primitives, Node.js config](https://vercel.com/docs/build-output-api/primitives).

Sentry relevance: if the launcher rewrites `Error.stack`, the Sentry SDK gets frames that already point to original sources. Debug ID lookup and server-side symbolication then fail or map twice. A Sentry setup that enables server maps on Vercel triggers this flag as a side effect. A probe must check the stack format on a real deploy.

### F5. `vercel` copies or symlinks `__server.func` for ISR, `functionRules`, schedules and observability routes

For each ISR route, observability route and scheduled-task function, Nitro creates another `.func` dir. With no custom config, it is a `junction` symlink to `__server.func`. With custom config (a `functionRules` match, or the schedule function), Nitro copies the whole `__server.func` with `fsp.cp` (`COPYFILE_FICLONE`, `verbatimSymlinks`) and writes a new `.vc-config.json`. The copy is byte for byte, maps included. Vercel docs allow a `.func` dir to be a symlink to another one.

Evidence: `src/presets/vercel/build-output.ts:60-148`; `src/presets/vercel/functions.ts:35-78`; dist `_presets.mjs:2013,2036,2293-2307`; [Vercel primitives, Functions](https://vercel.com/docs/build-output-api/primitives).

Sentry relevance: debug IDs stay valid, because copies are identical. An upload glob over `.vercel/output/functions/**` can find the same maps many times (same debug IDs). Whether `sentry-cli` follows the junction symlinks is **unverified**.

### F6. `vercel` `excludeFiles` deletes files from the function dirs after the copies

`vercel.functions.excludeFiles` and per-rule `excludeFiles` are globs relative to the function dir. Nitro removes matching files and empty dirs, keeps `.vc-config.json`, and throws if a pattern matches the handler. It runs this for the base function last, after every custom copy.

Evidence: `src/presets/vercel/exclude-files.ts:17-70,105-129`; `src/presets/vercel/build-output.ts:150-158`; `src/presets/vercel/functions.ts:66-69`.

Sentry relevance: a user can drop `**/*.map` from the deploy with this option. It runs in `compiled`, after bundler-time upload, so it does not break a Sentry upload that runs in a bundler hook. An upload that runs after the build does not find the maps.

### F7. `vercel` immutable static files move the client assets dir

With `vercel.immutableStaticFiles` on, `build:before` sets `buildAssetsDir` to `_vercel/immutable/<salt>/<framework>`. `compiled` writes `.vercel/output/immutable.json` with the file list. This changes client asset URLs, not server output.

Evidence: `src/presets/vercel/immutable.ts:38-67,69-109`; [Vercel primitives, Immutable static files](https://vercel.com/docs/build-output-api/primitives).

Sentry relevance: client map upload and `urlPrefix` settings must follow `buildAssetsDir`, not a fixed `/_nuxt/` or `/assets/` path.

### F8. Vercel does not bundle Node functions of the Build Output API again

The docs say Vercel bundles imported files only for Edge runtime functions. For a Node `.func` dir, the docs say the files below the dir are included. Nitro v3 has no Vercel Edge preset. **Docs only, no code check.**

Evidence: [Vercel primitives, Functions with Edge Runtime](https://vercel.com/docs/build-output-api/primitives); `src/presets/vercel/preset.ts:106`.

Sentry relevance: for the `vercel` preset, the uploaded maps match the deployed code, if F4 does not apply.

### F9. `cloudflare-module` rewrites chunks in `renderChunk` (order `post`), with a chained map

The preset adds `nitro:cloudflare-output-rewrites` to `rollupConfig.plugins`. In `renderChunk` with `order: "post"` (after minify), it parses the chunk with oxc. It removes bare `import "node:*"` statements and replaces `import.meta.url` with `import.meta.url || "file:///"` in `createRequire(...)` and `new URL(x, ...)` calls. It uses MagicString and returns a map (`hires: "boundary"`) when `sourcemap` is on, so the bundler chains it. This step is inside the bundle, not after `write()`.

Evidence: `src/presets/cloudflare/preset.ts:136-143`; `src/presets/cloudflare/output-plugins.ts:25-67,95-101,121-144`; dist `_presets.mjs:882-900`.

Sentry relevance: map chains stay correct. A Sentry `renderChunk` plugin can run before or after this one. The edits touch only import statements and `import.meta.url` call arguments, so an injected debug ID snippet survives. A Sentry snippet that uses `import.meta.url` in `new URL()` or `createRequire()` gets rewritten.

### F10. `cloudflare-module` writes `server/wrangler.json` with `no_bundle: true` and an ESModule rule

`compiled` calls `writeWranglerConfig(nitro, "module")`. `enableNodeCompat` sets `deployConfig ??= true`, so v3 writes the file unless the user sets `deployConfig: false`. The file goes to `output.serverDir/wrangler.json`. It merges Nitro overrides, `cloudflare.wrangler` from frameworks and modules, the user's `wrangler.json|jsonc|toml`, and defaults. Nitro overrides `main` (`index.mjs`, relative to `server/`) and `assets`. It sets `no_bundle: true` only if the merged config has no `no_bundle`. It adds the rule `{ type: "ESModule", globs: ["**/*.mjs", "**/*.js"] }` if no ESModule rule exists. It adds `nodejs_compat` for dates from 2024-09-23 to before 2026-08-04, and cron triggers for scheduled tasks.

Evidence: `src/presets/cloudflare/preset.ts:149-171`; `src/presets/cloudflare/utils.ts:253-263,294-436`; dist `_presets.mjs:755-800`.

Sentry relevance: the default v3 deploy uploads the Nitro chunks as they are, so bundle-time debug IDs and maps stay valid. A user or module that sets `no_bundle: false` turns on the double bundling of F13. A Sentry integration that adds Wrangler config through `cloudflare.wrangler` takes precedence over the user file.

### F11. `cloudflare-module` writes a redirect file outside `.output`, plus `package.json` and `package-lock.json`

`writeWranglerConfig` writes `<rootDir>/.wrangler/deploy/config.json` with `configPath` pointing to `server/wrangler.json`. Wrangler searches up from the cwd for this file on `deploy`, `dev` and `versions upload`, and loads the generated config instead of the user's. The `compiled` hook also writes `.output/package.json` (`main: "./server/index.mjs"`) and `.output/package-lock.json`. `writeCFHeaders(nitro, "assets")` writes `_headers` to the assets root, and `moveCFRedirects` renames the user `_redirects` from under `baseURL` to the assets root. Only static files move.

Evidence: `src/presets/cloudflare/utils.ts:117-184,438-446`; `src/presets/cloudflare/preset.ts:158-171`; [Wrangler configuration, generated configuration](https://developers.cloudflare.com/workers/wrangler/configuration/).

Sentry relevance: `wrangler deploy` from the project root uses the generated config, not the user's `wrangler.toml`. Sentry docs or tools that tell users to edit `wrangler.toml` (for example `upload_source_maps` or `no_bundle`) only work through Nitro's merge. The redirect file sits outside `.output`, so a CI that ships only `.output` and runs Wrangler elsewhere loses it.

### F12. With `no_bundle: true`, Wrangler uploads the files unchanged and finds maps through `sourceMappingURL`

`noBundleWorker` returns the entry file and the extra modules found by the rules under `base_dir` (default: the dir of `main`, so `.output/server`). It does not transform code. `find_additional_modules` defaults to true with `no_bundle`. For map upload, Wrangler scans each module for a trailing `//# sourceMappingURL=` comment. It skips trailing `//# debugId=` comments, and the code comment names `sentry-cli sourcemaps inject` as the reason. Wrangler changes `file` and `sources` in the uploaded copy only. It rejects `data:` URL maps. Docs and code disagree on the default. The docs say maps upload by default from Wrangler 4.150.0. Wrangler `main` uploads them by default only when Workers Observability is on. Nitro never sets `upload_source_maps`.

Evidence: [`no-bundle-worker.ts`](https://github.com/cloudflare/workers-sdk/blob/main/packages/wrangler/src/deployment-bundle/no-bundle-worker.ts); [`source-maps.ts` L16-21, L176-258](https://github.com/cloudflare/workers-sdk/blob/2e19c17f9f2a160ff19b698b4a06b79aea3a2b00/packages/wrangler/src/deployment-bundle/source-maps.ts#L16-L258); [Wrangler configuration, find_additional_modules](https://developers.cloudflare.com/workers/wrangler/configuration/#find-additional-modules); [Workers source maps](https://developers.cloudflare.com/workers/observability/source-maps/).

Sentry relevance: Sentry debug ID injection (code snippet plus `//# debugId=`) and Cloudflare map upload work together on v3. The `**/*.mjs` and `**/*.js` rule uploads every JS file under `.output/server` as a module, including any extra file a Sentry integration writes there. `.map` files are not modules.

### F13. Nitro v2: `wrangler deploy` bundles the Nitro output again with esbuild by default

v2 `writeWranglerConfig` writes no `no_bundle` and no `rules`. v2 also writes `wrangler.json` only when `deployConfig` is set or the build runs on Workers Builds (`provider === "cloudflare_workers"`, which `std-env` sets from `WORKERS_CI`). Without it, the preset deploy command is `npx wrangler deploy .output/server/index.mjs --assets ...`. In both cases Wrangler bundles `index.mjs` with esbuild, unless the user config has `no_bundle`. Wrangler runs esbuild with `sourcemap: true`. esbuild reads the input file's `sourceMappingURL` and chains the Nitro map, so Cloudflare's own traces can still reach original sources.

Evidence: v2 `src/presets/cloudflare/utils.ts:198-207,276-425`; v2 `src/presets/cloudflare/preset.ts:165-194`; `nitropack dist/presets/cloudflare/utils.mjs:147-148,196-293`; `dist/presets/cloudflare/preset.mjs:155-172`; [std-env `providers.ts` L82](https://github.com/unjs/std-env/blob/main/src/providers.ts#L82); [Wrangler `bundle.ts` L377-404](https://github.com/cloudflare/workers-sdk/blob/629f135e4259c6a19aa9331a7346d993b8ef328a/packages/wrangler/src/deployment-bundle/bundle.ts#L377-L404); [esbuild `bundler.go` L641-660](https://github.com/evanw/esbuild/blob/f6058f8364fe7ab91ca57a83e02577ed74c9cae4/internal/bundler/bundler.go#L641-L660).

Sentry relevance: this is the step that can break debug IDs. Maps uploaded to Sentry from `.output/server` describe the Nitro chunks, but Cloudflare runs esbuild's output. Injected debug ID snippets survive as code. Their stack keys then point to the esbuild file, and their maps do not match it. The `//# debugId=` comment probably does not survive esbuild. **Unverified, probe needed.** This affects Nuxt 4 (nitropack 2) on `cloudflare-module`. Hosts do not set `deployConfig` or `no_bundle` (no match in `@nuxt/nitro-server`, `nuxt`, SolidStart, TanStack Start or vinxi packages).

### F14. Other Nitro v2 deltas for the three presets

- `node-server`: no post-step, as in v3.
- `vercel`: the base function is `functions/__fallback.func` (v3: `__server.func`). v2 does not set `shouldAddSourcemapSupport`. Extra function dirs are always symlinks (ISR and observability routes). v2 has no `functionRules` copies and no `excludeFiles`. The function config also writes `runtime` in `compiled`.
- `cloudflare-module`: no `cloudflareOutputRewrites` plugin. `writeCFHeaders(nitro, "public")` writes `_headers` to the public dir. `moveCFRedirects` does not exist.

Evidence: v2 `src/presets/vercel/preset.ts:28-48`; v2 `src/presets/vercel/utils.ts:67-150`; `nitropack dist/presets/vercel/preset.mjs:23`, `dist/presets/vercel/utils.mjs:56,70,96`; v2 `src/presets/cloudflare/preset.ts:153-194`.

Sentry relevance: path globs for Vercel uploads differ between v2 and v3 (`__fallback.func` and `__server.func`). Runtime remapping on Vercel (F4) is a v3-only risk.

## Which steps can break source maps or debug IDs

| Step | Preset | Changes JS or maps? | Risk |
|------|--------|---------------------|------|
| `renderChunk` output rewrites | cloudflare-module (v3) | Yes, in bundle, map chained | Low (F9) |
| `wrangler.json`, redirect, `package.json` | cloudflare-module | No | None on disk. Config precedence (F10, F11) |
| Wrangler upload with `no_bundle: true` | cloudflare-module (v3 default) | No | None (F12) |
| Wrangler esbuild re-bundle | cloudflare-module (v2 default, v3 with `no_bundle: false`) | Yes, after Nitro | **High** (F13) |
| `.vc-config.json`, `config.json` | vercel | No | None |
| `shouldAddSourcemapSupport` | vercel (v3, `sourcemap` on) | No, runtime only | **Medium, unverified** (F4) |
| Copies and symlinks of `__server.func` | vercel (v3) | No, duplicates | Low: duplicate uploads (F5) |
| `excludeFiles` | vercel (v3) | Deletes files | Low: late uploads miss maps (F6) |
| (none) | node-server | No | None (F2) |

## Open questions / for other tickets

- **Ticket 07.** The rolldown and rollup CLI builders call `build.write()` but never `build.close()`, in v3 (`src/build/rolldown/prod.ts:30-31`, `src/build/rollup/prod.ts:27-32`) and v2 (`dist/core/index.mjs:1691-1696`). If `closeBundle` runs only on `close()`, a Sentry plugin that uploads in `closeBundle` never runs in CLI mode. Not verified against rollup and rolldown.
- **Ticket 12/14 (probes).** Build a nitropack 2 `cloudflare-module` app with Sentry debug IDs, run `wrangler deploy --dry-run --outdir`, and check whether the snippet, the `//# debugId=` comment and the map still match. Also deploy a v3 `vercel` app with `sourcemap: true` and check whether `error.stack` is remapped at runtime.
- **Ticket 15.** Wrangler adds middleware only for `targetConsumer === "dev"` (`bundle.ts:200-240`). In dev the deployed code differs from the build output.
- **Client maps in public dirs.** Cloudflare docs say to keep server maps out of the public assets dir. Nitro keeps server maps in `server/`, but client maps in `.output/public` or `.vercel/output/static` are served publicly unless deleted.
- **Map conflict.** Wrangler docs say maps upload by default from 4.150.0. Wrangler `main` ties the default to Workers Observability. Recheck when a probe pins a Wrangler version.
- **Worker module names in stacks.** With `no_bundle`, module names are paths relative to `.output/server`. The frame file names that Workers report decide how a Sentry `RewriteFrames` setup must work. Not checked here.
