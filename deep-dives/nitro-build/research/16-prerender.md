# 16: What prerendering adds to the build

Ticket: [16-prerender](../issues/16-prerender.md). Light pass.

Sources (read-only):

- `$SRC/git/nitro-v3` at `0008d73` (version `3.0.261211-rc`).
- `$SRC/git/nitro-v2` (version `2.14.0`).
- Three new probes, each with a `README.md` and the logs in `outputs/<variant>/`:
  - `~/Documents/DEV/nitro-probes/v3-prerender/`: copy of `v3-cli` (CLI mode, rolldown), variant `outputs/sourcemap/`.
  - `~/Documents/DEV/nitro-probes/v3-prerender-vite8/`: copy of `v3-vite8` (plugin mode, `vite build`), variant `outputs/sourcemap/`.
  - `~/Documents/DEV/nitro-probes/v2-prerender/`: copy of `v2-cli`, variant `outputs/default/`.

  Each probe prerenders `/about` through `routeRules`. A Nitro plugin `server/plugins/fake-sentry-init.ts` stands in for a Sentry init. It writes one JSON line to `runtime.jsonl` when it runs. The shared hook logger (`_probe-tools/hook-logger.mjs`) writes `hook-order.jsonl`.

Paths below use `$SRC` for `/Users/sigridh/Documents/DEV/nitro-probes/_sources`, `$V3` for `$SRC/git/nitro-v3`, `$V2` for `$SRC/git/nitro-v2`, `$PROBES` for `/Users/sigridh/Documents/DEV/nitro-probes` and `$REPO` for `/Users/sigridh/.t3/worktrees/sentry-javascript/1362bcd0-a6e90d4864f0cb39`.

## Answer

When at least one route is prerendered, `build` makes a second Nitro instance with the `nitro-prerender` preset. That instance bundles the whole app a second time into `node_modules/.nitro/prerender/` (v2: `.nitro/prerender/`). Then the build runs this bundle and fetches each route from it.

So app code runs at build time. Every Nitro plugin runs, and a Sentry init in a plugin or in an ssr service runs too. In v3 it runs in a Node worker thread of the build process. In v2 it runs in the main thread of the build process. The code sees `import.meta.dev === false`, `import.meta.prerender === true` and `import.meta.preset === "nitro-prerender"`. It never sees the target preset. It is always a Node bundle, also when the target is `cloudflare-module`.

The prerender bundle writes maps when `sourcemap` is on, because the second instance reads the same config. These maps and the bundle stay in `node_modules/.nitro/prerender/`. Only the prerendered pages go to `.output/public/`.

Nitro modules run twice. On the second instance, `build:before`, `build:config` (and `rollup:before`) and `compiled` fire. `close` does not fire.

## Findings: Nitro v3

### F1. Prerender builds a second Nitro instance only when there are routes to prerender

`prerender()` collects routes from `prerender.routes`, from route rules with `prerender: true`, and from the `prerender:routes` hook. With no routes and `crawlLinks` off, it returns and builds nothing. Otherwise it calls `createNitro` again with `preset: "nitro-prerender"`. That preset writes the server to `{{ buildDir }}/prerender` and sets `externals: { noTrace: true }`. In the CLI probe, the build log shows `Initializing prerenderer` before `Building server`.

Evidence: `$V3/src/prerender/prerender.ts:37-58` (routes), `:63-79` (second `createNitro`); `$V3/src/presets/_nitro/nitro-prerender.ts:3-14`; `$PROBES/v3-prerender/outputs/sourcemap/build.log`.

Sentry relevance: an app with no prerendered route has no second build. Tests of Sentry's build hooks need a prerendered route, or they miss this path.

### F2. The prerender bundle uses rolldown or rollup, also in plugin mode, and reuses the built Vite services

With the `rolldown` or `rollup` builder, the prerender instance uses the same builder. With the `vite` builder, it uses `rolldown` when it can resolve it, else `builder: false` (no bundle, it runs the sources). The prerender instance gets the parent's `_serviceLoader`, so it bundles the Vite `ssr` service output again. In the Vite 8 probe, no `vite` plugin hook fires between the client build and the `nitro` environment build. The prerender bundle has `_ssr/ssr.mjs`, and its map has one source: `../../vite/services/ssr/index.js`.

Evidence: `$V3/src/prerender/prerender.ts:73` and `:457-464` (`prerenderBuilder`), `:80-81` (`_serviceLoader`), `:490-494` (`builder: false` path); `$PROBES/v3-prerender-vite8/outputs/sourcemap/hook-order.jsonl` (the prerender build logs only `bundler(rolldown)` events); `node_modules/.nitro/prerender/_ssr/ssr.mjs.map` in that probe.

Sentry relevance: a Sentry Vite plugin does not run on the prerender bundle in plugin mode. A Sentry Nitro module does (F6). Code that a Vite plugin injects into the `ssr` service still reaches the prerender bundle, because Nitro bundles the service output again.

### F3. App code runs at build time, in a Node worker thread of the build process

`createPrerenderer` calls `build(nitroRenderer)` and then starts the bundle entry with `env-runner` (`runner: "node-worker"`). The entry imports `#nitro/virtual/polyfills` and calls `useNitroApp()`, so all Nitro plugins run. In both v3 probes, the fake init plugin evaluates and its setup runs with `isMainThread: false` and the entry URL `node_modules/.nitro/prerender/...`. In the Vite probe, the `ssr` service entry also evaluates. When prerendering ends, `prerenderer.close()` stops the worker. The worker entry calls the runtime `close` hook in its `close` export.

Evidence: `$V3/src/prerender/prerender.ts:95`, `:414`, `:496-508`; `$V3/src/presets/_nitro/runtime/nitro-prerenderer.ts:1-11`; `$PROBES/v3-prerender/outputs/sourcemap/runtime.jsonl`; `$PROBES/v3-prerender-vite8/outputs/sourcemap/runtime.jsonl` (`plugin-module-eval`, `plugin-setup`, `ssr-entry-eval`).

Sentry relevance: a Sentry server init in a Nitro plugin or in an ssr entry runs during `build` and can send events and spans for the prerender requests. The Nuxt SDK already skips its server init there (`$REPO/packages/nuxt/src/server/sdk.ts:34-38`, flag from `import.meta.prerender` in `$REPO/packages/nuxt/src/vite/utils.ts:280`). Other Nitro-based SDKs need the same guard.

### F4. Build-time env: production flags, `nitro-prerender` preset, `$prerender` config layer, `NODE_ENV` not replaced

The prerender bundle gets `import.meta.dev = false`, `import.meta.prerender = true` and `import.meta.preset = "nitro-prerender"`. The config loads with `envName: [<app envName>, "prerender"]`, so both the `$production` and the `$prerender` layers apply, and `$prerender` wins (probe: `probeLayer: "prerender"`). Nitro does not replace `process.env.NODE_ENV` in the rolldown bundle. The code reads it from the build process. In the CLI probe it was unset. Under `vite build` it was `"production"`, because Vite sets it in the process. The prerender preset does not extend a worker preset, so the bundle is a Node bundle with external, untraced dependencies (`file://` imports into the project's `node_modules`), also when the target preset is `cloudflare-module`.

Evidence: `$V3/src/build/config.ts:17-29` (`import.meta` values); `$V3/src/prerender/prerender.ts:77-79`, `$V3/src/config/loader.ts:102-108` (`envName`); `$V3/src/build/plugins.ts:62-69` (no trace); runtime lines in both v3 probes; `node_modules/.nitro/prerender/_routes/throw.mjs` in `$PROBES/v3-prerender` (imports `ms` from a `file://` path). External deps: [05 F9](05-externals-and-tracing.md).

Sentry relevance: `import.meta.prerender` (or `import.meta.preset === "nitro-prerender"`) is the reliable build-time signal. `NODE_ENV` and the target preset are not. A Cloudflare SDK init runs in Node during prerender, with the Node globals and dependencies from `node_modules`.

### F5. The prerender bundle writes its own maps, and none of its files reach `.output`

The second instance loads the same `nitro.config`, so `sourcemap` has the same value. With `sourcemap: true`, the CLI probe wrote 6 maps (13 files) and the Vite probe wrote 9 maps (19 files) to `node_modules/.nitro/prerender/`. The only files that prerender adds to `.output` are the pages in `.output/public/` (`about`, `ssr-page/index.html`). `.output/server/` has no file from the prerender bundle. The prerender bundle stays on disk after the build.

Evidence: `hook-order.jsonl` lines `bundler:generateBundle` with `"maps":6` / `"maps":9` for `preset: nitro-prerender`; `find node_modules/.nitro .output -type f` in `$PROBES/v3-prerender` and `$PROBES/v3-prerender-vite8`.

Sentry relevance: no prerender map needs an upload, because no prerender code ships. An upload or debug ID step that globs `node_modules/.nitro` or the whole project picks up these throwaway maps.

### F6. Modules run twice, and the build hooks fire on the prerender instance

Module `setup` runs once per instance. On the prerender instance, `build:before`, `rollup:before`, `build:config` and `compiled` fire. `close` does not fire, because nothing calls `nitroRenderer.close()`. `vite:compile:before` fires only on the parent. `prerender:config` and `prerender:init` fire on the parent and get the child config or instance.

Order in CLI mode: parent `module:setup`, child `module:setup`, `prerender:init`, child build hooks to child `compiled`, then parent `build:before` to parent `compiled`, then parent `close`. In plugin mode, the parent's `build:before` and `build:config` come first (inside the Vite `config` hook), then the `ssr` and `client` builds, then the child, then the parent's `nitro` environment build.

Evidence: `$PROBES/v3-prerender/outputs/sourcemap/hook-order.jsonl`; `$PROBES/v3-prerender-vite8/outputs/sourcemap/hook-order.jsonl`; `$V3/src/prerender/prerender.ts:76`, `:83` (no `nitroRenderer.close()` in the file); `$V3/src/build/vite/prod.ts:102-125`.

Sentry relevance: every Sentry `build:config`, `rollup:before` or `compiled` hook runs on a throwaway bundle first. `$REPO/packages/nitro/src/sourceMaps.ts:28-31` and `$REPO/packages/nuxt/src/vite/addServerConfig.ts:189` already return early for `preset === 'nitro-prerender'`. A hook on `close` does not need that guard in v3.

### F7. In the prerender `compiled` hook, `output.dir` is the app's `.output`, and `.output/nitro.json` is the prerender one

`prerender()` sets `nitroRenderer.options.output.dir` to the parent's `output.dir`. `serverDir` stays `node_modules/.nitro/prerender/`. The prerender build calls `writeBuildInfo`, which writes `.output/nitro.json` with `preset: "nitro-prerender"`. The parent build writes that file again later. A probe `compiled` hook read `nitroJsonPreset: "nitro-prerender"` on the child and `"node-server"` on the parent.

Evidence: `$V3/src/prerender/prerender.ts:92`; `$V3/src/build/info.ts:66`, `:94`; `$PROBES/v3-prerender/outputs/sourcemap/nitro-json.jsonl`.

Sentry relevance: a hook that derives paths from `output.dir` or reads `nitro.json` gets mixed values on the prerender instance. Check the preset, not the paths.

### F8. Config changes that the parent makes in hooks do not reach the prerender instance

The prerender config is the parent's `_config` (the inline overrides) plus a few fields. The second `createNitro` loads `nitro.config` again. A change that a module makes to `nitro.options` on the parent is lost, unless the module makes it again on the child. A module that branches on the preset takes the `nitro-prerender` branch on the child. The Sentry Nuxt module uses `prerender:config` to add its Cloudflare entry plugin to the child for this reason.

Evidence: `$V3/src/prerender/prerender.ts:63-79`; `$REPO/packages/nuxt/src/vite/cloudflare.ts:57-60`.

Sentry relevance: a Sentry module that must change the prerender bundle (for example, to set the flag that skips init) must do it per instance in `setup`, or through `prerender:config`. A change made only on the parent's options does not reach the child.

## v2 delta (nitropack 2.14.0)

### V1. Same shape: second instance, rollup, modules and build hooks run twice

v2 also calls `createNitro` with `preset: "nitro-prerender"` and builds into `{{ buildDir }}/prerender` (`.nitro/prerender/` by default). Its preset extends `node` and sets `externals: { trace: false }`. In the probe, module `setup` ran twice, and `build:before`, `rollup:before` and `compiled` fired for `nitro-prerender` before the `node-server` build. The prerender build wrote 6 maps. Only `.output/public/about/index.html` reached `.output`.

Evidence: `$V2/src/core/prerender/prerender.ts:66-86`; `$V2/src/presets/_nitro/nitro-prerender.ts:3-17`; `$PROBES/v2-prerender/outputs/default/hook-order.jsonl`.

Sentry relevance: the same `preset === 'nitro-prerender'` guard covers v2.

### V2. v2 runs the prerender bundle in the main thread of the build process

v2 imports the bundle entry with a dynamic `import()` in the build process and calls `closePrerenderer()` (the runtime `close` hook) at the end. The entry also calls `trapUnhandledNodeErrors()`. The probe init ran with `isMainThread: true`.

Evidence: `$V2/src/core/prerender/prerender.ts:98-100`, `:346`; `$V2/src/presets/_nitro/runtime/nitro-prerenderer.ts:1-11`; `$PROBES/v2-prerender/outputs/default/runtime.jsonl`.

Sentry relevance: a Sentry init during a v2 prerender lives in the build process itself. Its global state and process handlers stay there until the build exits. The v3 worker isolates them.

### V3. v2 replaces `process.env.NODE_ENV` with `"prerender"` in bundled code

The v2 rollup config sets `NODE_ENV = "prerender"` for the `nitro-prerender` preset and replaces `process.env.NODE_ENV` and `import.meta.env.NODE_ENV` with it. The probe plugin read `nodeEnv: "prerender"`. External dependencies (all npm packages in a v2 prerender) still read the real value from the process.

Evidence: `$V2/src/rollup/config.ts:212-216`, `:264-275`; `$PROBES/v2-prerender/.nitro/prerender/index.mjs` (`nodeEnv: "prerender"`).

Sentry relevance: in v2, bundled app code and an external `@sentry/*` package can see two different `NODE_ENV` values in one prerender run. Use `import.meta.prerender`, which v2 also sets.

## Open questions / for other tickets

- Hosts in embedded mode (Nuxt 4) pass the whole Nitro config as `_config`. Do host hooks and the Sentry Nuxt module see the same double run there? The guards in `$REPO/packages/nuxt` say yes; no probe checked it in this ticket.
- `builder: false` prerender (vite builder without a resolvable rolldown) calls `build:before` and `compiled` but not `build:config`. No probe checked it.
- Do SolidStart 2 and TanStack Start prerender through Nitro's prerenderer or through their own? If their own, F3 to F7 do not apply.
