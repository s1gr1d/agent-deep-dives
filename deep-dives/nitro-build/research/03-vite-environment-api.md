# How does plugin mode use the Vite Environment API?

Ticket: [03-vite-environment-api](../issues/03-vite-environment-api.md)

Versions: `nitro@3.0.261211-rc` (npm dist), `vite@8.4.4` (npm dist). I read the Nitro git clone (`nitrojs/nitro` main, commit `0008d73`) for readable source and compared each cited part with the npm dist. They match.

Paths:

- `N` = `~/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/dist`
- `NG` = `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3/src`
- `V` = `~/Documents/DEV/nitro-probes/_sources/npm/vite_8.4.4/package/dist/node`

All paths below expand to absolute paths under `/Users/sigridh/Documents/DEV/nitro-probes/_sources/`.

## Answer

In plugin mode, Nitro adds three kinds of Vite environments: one `nitro` environment, one environment per Nitro service (usually `ssr`), and `client`. Nitro forces `builder.sharedConfigBuild: true`, so all environments use one resolved config and one set of plugin instances. Nitro's `buildApp` hook (order `post`) builds every environment except `nitro` first, in the key order of `config.environments`. Then it builds `nitro` last. The `nitro` environment writes the final server code to `.output/server/index.mjs`. The `ssr` service output goes to `node_modules/.nitro/vite/services/ssr/`, and the `nitro` build bundles it a second time.

A user Vite plugin without `applyToEnvironment` runs in every environment. Its per-environment hooks (`buildStart`, `transform`, `renderChunk`, `generateBundle`, `writeBundle`, `closeBundle`) run once per built environment, so usually three times. Its `config` and `configResolved` hooks run once. Because of `sharedConfigBuild: true`, the `sharedDuringBuild` flag has no effect under Nitro: the plugin is one object for all environments.

## Findings

### 1. Nitro adds `nitro`, one environment per service, and `client`

The `nitro:env` `config` hook returns `environments = { ...services, nitro, client }`. Services come from the Nitro `services` option. If the user sets no `ssr` service, Nitro looks for an `entry-server` file and registers it as the `ssr` service. In `configEnvironment`, Nitro also registers any other server-consumer environment that has a string input as a service.

Evidence:
- `N/_chunks/nitro6.mjs:846-853` (`environments = { ...createServiceEnvironments(ctx), nitro: createNitroEnvironment(ctx) }`, then `environments.client`). Source: `NG/build/vite/plugin.ts:137-157`.
- Auto-detection of the `ssr` entry: `NG/build/vite/plugin.ts:580-598`, `NG/build/services.ts:9-17`.
- Auto-registration of other server environments: `NG/build/vite/plugin.ts:192-212`.
- Vite adds `client` only if missing, and adds `ssr` in build only if `config.ssr` or `build.ssr` is set: `V/chunks/node.js:38713-38720`.

Sentry relevance: a Sentry Vite plugin sees at least `client` and `nitro` in every Nitro plugin-mode build, plus `ssr` (or other service names) when the app has an SSR entry. It must not assume the names `client`/`ssr` only.

### 2. The `nitro` environment holds the final server code

The `nitro` environment has `consumer: "server"`. Its input is `nitro.options.entry`, and its output is `nitro.options.output.serverDir` with `entryFileNames: "index.mjs"`. In production, `resolve.noExternal` is `true`, so Vite inlines all dependencies. Nitro's own externals plugin then decides what stays external.

Evidence:
- `N/_chunks/nitro6.mjs:13-31` (`getBundlerConfig`: `input`, `dir: nitro.options.output.serverDir`, `entryFileNames: "index.mjs"`). Source: `NG/build/vite/bundler.ts:39-55`.
- `N/_scan-watch.mjs:42-60` (`createNitroEnvironment`: `consumer: "server"`, `build.rollupOptions`/`rolldownOptions` = Nitro bundler config, `noExternal`). Source: `NG/build/vite/env.ts:19-50`.

Sentry relevance: the server files that run in production (and that need debug IDs and uploaded maps) come from the `nitro` environment build, not from `ssr`. Code that filters on `environment.name === "ssr"` misses the deployed server bundle.

### 3. Service environments (`ssr`) build to an intermediate folder, and `nitro` bundles that output again

Each service environment writes to `<buildDir>/vite/services/<name>` (default `buildDir` is `node_modules/.nitro`) with `emptyOutDir: true`. `nitro:main` `generateBundle` writes `nitro-service.json` with the entry file name. In production, the Nitro virtual module `#nitro/virtual/services` emits `import("<abs path to service entry>")`. The `nitro` build therefore bundles the service output a second time. When `sourcemap` is on, the `nitro:service-sourcemap` plugin loads `<file>.map` next to each service file, so the final map can chain back past the intermediate file.

Evidence:
- Output folder: `N/_scan-watch.mjs:86-99` (`outDir: join(buildDir, "vite/services", name)`). Source: `NG/build/vite/env.ts:80-100`.
- Default `buildDir`: `N/_chunks/nitro.mjs:24`.
- Service manifest: `NG/build/vite/plugin.ts:346-386`.
- Loader: `N/_chunks/nitro6.mjs:88-91` (`import: resolve(buildDir, "vite/services", name, entry)`). Source: `NG/build/vite/services.ts:21-33`.
- Virtual module emits `import(id)` (bundled, not `importUnbundled`): `N/_build/common.mjs:13058-13070`. Source: `NG/build/virtual/services.ts:10-27`.
- Map chaining: `N/_build/common.mjs:17720` (`nitro:service-sourcemap`), added only when `sourcemap && !dev`: `N/_chunks/nitro6.mjs:18`. Source: `NG/build/plugins/service-sourcemap.ts:4-25`.
- Service environments externalize `nitro/*` in production: `NG/build/vite/env.ts:92`.

Sentry relevance: this is double bundling. A plugin that injects a debug ID snippet or uploads maps in the `ssr` build acts on an intermediate file. The `nitro` build then re-bundles that code (snippet included) into new chunks. Uploading `ssr` maps is wasted work, and an injected snippet from `ssr` can end up inside a `nitro` chunk that gets its own debug ID. Whether this gives two snippets in one deployed chunk is unverified (probe ticket).

### 4. Build order: `buildApp` hooks, then Nitro's own loop

`vite build` uses `createBuilder` and then `builder.buildApp()`. Nitro's config sets `builder`, so Vite uses the app builder, not the legacy single-environment build. `builder.buildApp()` calls the plugin `buildApp` hooks in sorted order: `pre` and normal hooks first, then the `builder.buildApp` config option, then `post` hooks. If no environment is built after that, Vite builds all of them.

Nitro registers two `buildApp` hooks:

1. `nitro:prepare` (order `pre`): cleans the output folder before any build.
2. `nitro:main` (order `post`): calls `buildEnvironments`.

`buildEnvironments` runs two stages:

- Stage 1: loop over `builder.environments` in key order. Skip `nitro`, skip any environment without `rollupOptions.input`, skip any environment with `isBuilt`. Build the rest.
- Stage 2: copy public assets, prerender, call `vite:compile:before`, build `nitro`, then `nitro.close()`, then the Nitro `compiled` hook, then `writeBuildInfo`.

With no user `environments`, the key order is the order Nitro returns: services (e.g. `ssr`), `nitro`, `client`. So a typical build is `ssr`, then `client`, then `nitro`. Vite merges plugin config into the existing config, so environments that the user config or an earlier plugin defines come first.

Evidence:
- `vite build` CLI: `V/cli.js:1033-1045`. App builder choice: `V/chunks/node.js:36021`.
- Hook order and fallback: `V/chunks/node.js:36027-36042`. Docs: https://vite.dev/guide/api-environment-frameworks#the-buildapp-plugin-hook ("hooks with order `'pre'` or `null` run first, then the configured `builder.buildApp`, then hooks with order `'post'`").
- Nitro hooks: `N/_chunks/nitro6.mjs:958-962` (`nitro:main` `buildApp` `post`), `N/_chunks/nitro6.mjs:1029-1040` (`nitro:prepare` `buildApp` `pre`).
- Two stages: `N/_chunks/nitro6.mjs:217-265`. Source: `NG/build/vite/prod.ts:24-142`.
- Merge keeps existing keys first: `V/chunks/node.js:4545` (`merged = { ...defaults }`), `V/chunks/node.js:39311` (`conf = mergeConfig(conf, res)`).
- CLI mode (`nitro build` with the Vite builder) uses the same path: `createBuilder` with the Nitro plugin, then `builder.buildApp()`. The user's `nitro()` call returns `[]` there. `N/_build/vite.build.mjs:3-17`, `N/_chunks/nitro6.mjs:788`.

Sentry relevance: the `nitro` environment build is always the last Vite build. A Sentry plugin that wants to act once on the final output can do it in the `nitro` environment's `writeBundle`/`closeBundle`, or in its own `buildApp` hook with order `post`. But Nitro's `compiled` hook (where presets such as `vercel` and `cloudflare-module` write their deploy files, see `NG/presets/vercel/preset.ts:46,80`) runs after the `nitro` Vite build ends. A plugin `buildApp` `post` hook registered after Nitro's would run after it. Whether that is true for plugins listed after `nitro()` is unverified.

### 5. `sharedConfigBuild: true` makes all environments share one config and one set of plugin instances

Nitro's `nitro:main` `config` hook returns `builder: { sharedConfigBuild: true }`. With that flag, `createBuilder` uses the same resolved config for every environment. Without it, Vite resolves the config again per environment and creates new plugin instances. Only then does `sharedDuringBuild` (or `builder.sharedPlugins`) matter: it swaps the new instance for the shared one. So under Nitro, every plugin is one object across all environments, with or without `sharedDuringBuild`. Nitro still sets `sharedDuringBuild: true` on its own plugins, which has no effect while `sharedConfigBuild` is on.

A plugin `config` hook return overrides the user config, so a user `builder.sharedConfigBuild: false` loses against Nitro unless a later plugin sets it again.

Evidence:
- `N/_chunks/nitro6.mjs:944` (`builder: { sharedConfigBuild: true }`). Source: `NG/build/vite/plugin.ts:305-307`.
- `V/chunks/node.js:36064-36085` (`if (!configBuilder.sharedConfigBuild) { ... resolveConfigToBuild ... patchPlugins ... sharedDuringBuild }`).
- Defaults `sharedConfigBuild: false`, `sharedPlugins: false`: `V/chunks/node.js:35999-36002`. Types and docs: `V/index.d.ts:2241-2248`, `V/index.d.ts:3222-3236`, https://vite.dev/guide/api-environment-plugins#shared-plugins-during-build.

Sentry relevance: a Sentry Vite plugin has one instance and one closure state for `client`, `ssr` and `nitro`. Any state such as "files to upload", "debug IDs seen", or "upload done" leaks between environments unless the plugin keys it by `this.environment` (Vite exports `perEnvironmentState` for this, `V/index.d.ts:2022`). The same plugin without Nitro (default `sharedConfigBuild: false`) gets one instance per environment, so its behavior changes when Nitro is present.

### 6. Hook counts for a user plugin without `applyToEnvironment`

`resolveEnvironmentPlugins` puts every top-level plugin into each environment's plugin list, unless `applyToEnvironment` filters it. Vite then passes `environment.plugins` to rolldown for each environment build. So:

| Hook | Runs (build, typical `ssr` + `client` + `nitro`) |
| --- | --- |
| `config`, `configResolved` | once (one shared config) |
| `configEnvironment` | once per environment, at config time (3) |
| `buildApp` | once |
| `buildStart`, `resolveId`, `load`, `transform`, `renderChunk`, `generateBundle`, `writeBundle`, `closeBundle` | once per built environment (3) |

An environment with no input is not built (for example `client` when the app has no renderer template and no client input), so its build hooks do not run.

Evidence:
- `V/chunks/node.js:5084-5104` (`resolveEnvironmentPlugins`), `V/chunks/node.js:38993` (per-environment plugin lists).
- `V/chunks/node.js:35479` (`environment.plugins` passed to rolldown per build).
- `V/chunks/node.js:39316-39328` (`configEnvironment` called for each environment name).
- Docs: https://vite.dev/guide/api-environment-plugins#per-environment-hooks-and-global-hooks ("Global hooks are called a single time", "Per-environment hooks are called once for each environment").
- Skip without input: `N/_chunks/nitro6.mjs:225`.

Sentry relevance: an upload step in `writeBundle` or `closeBundle` runs three times, once per environment, with three different output folders (`.output/public`, `node_modules/.nitro/vite/services/ssr`, `.output/server`). A plugin that deletes maps after upload runs three times too, and the `ssr` pass deletes maps that `nitro:service-sourcemap` still needs for the `nitro` build (ordering in finding 4). That last effect is inferred from code, not seen in a build.

### 7. `applyToEnvironment` and `perEnvironmentPlugin` limit where a plugin runs

`applyToEnvironment(environment)` runs at config time, after `configResolved`, once per environment. Return `false` to skip the environment, `true` to apply the plugin as is, or a plugin (or array) to use instead. `perEnvironmentPlugin(name, fn)` is a helper that returns `{ name, applyToEnvironment: fn }`. A plugin returned from `applyToEnvironment` loses its `config`, `configEnvironment`, `configureServer` and `configResolved` hooks, and Vite logs a warning. Nitro uses this mechanism for its own plugins: `nitro:prepare` applies to `nitro` only, `nitro:init` returns extra plugins for `nitro` only, and `nitro:dev-service-proxy`, `nitro:require-externals` and `nitro:server-aliases` apply to server environments other than `nitro`.

Evidence:
- `V/chunks/node.js:5077-5104` (ignored hooks list and `resolveEnvironmentPlugins`), `V/chunks/node.js:5107-5112` (`perEnvironmentPlugin`).
- Docs: https://vite.dev/guide/api-environment-plugins#per-environment-plugins-using-the-applytoenvironment-hook.
- Nitro uses: `N/_chunks/nitro6.mjs:827-838` (`nitro:init`), `N/_chunks/nitro6.mjs:1033` (`nitro:prepare`), `N/_chunks/nitro6.mjs:98`, `:604`, `:635`.

Sentry relevance: a Sentry plugin can use `applyToEnvironment: (env) => env.name === "nitro" || env.config.consumer === "client"` to skip the intermediate `ssr` build. It cannot move its `config`/`configResolved` logic into the returned per-environment plugin, because Vite drops those hooks there.

### 8. Nitro's production rolldown plugins run after normal user plugins in the `nitro` environment

Nitro passes its bundler config (with its own plugins: externals, virtual modules, `nitro:service-sourcemap`, and others) as `build.rolldownOptions` of the `nitro` environment. Vite applies `build.rolldownOptions.plugins` through the internal `vite:rollup-options-plugins` per-environment plugin. That plugin sits in `buildPlugins.pre`, which comes after normal user plugins and before `enforce: "post"` user plugins. So in the `nitro` environment the order is: `enforce: "pre"` user plugins, Vite core, normal user plugins (Nitro's Vite plugins are here too), Nitro's rolldown plugins, `enforce: "post"` user plugins. Hook-level `order` can still change this per hook.

Evidence:
- `V/chunks/node.js:34884` (`...prePlugins`), `:34921` (`...normalPlugins`), `:34927` (`...buildPlugins.pre`), `:34930` (`...postPlugins`).
- `V/chunks/node.js:35432-35435` (`vite:rollup-options-plugins` returns `environment.config.build.rolldownOptions.plugins`).
- `N/_scan-watch.mjs:42-51` (`build.rolldownOptions: ctx.bundlerConfig.rolldownConfig`).
- Type docs for the tiers: `V/index.d.ts:2264-2275`.

Sentry relevance: in the `nitro` environment, a normal-tier Sentry `transform` sees code before Nitro's own transforms. A Sentry `renderChunk` or `generateBundle` for debug IDs runs after Nitro's plugins only if it uses `enforce: "post"` or `order: "post"`. Which Nitro plugins touch maps or chunk code at those hooks belongs to ticket 04.

### 9. Nitro sets `build.sourcemap` per environment, which overrides the top-level `build.sourcemap`

Nitro sets `build.sourcemap: nitro.options.sourcemap` on the `nitro` environment and on every service environment. The Nitro default is `false`. Vite builds each environment's options as `mergeConfig(topLevelDefaults, environmentOptions)`, and a non-null environment value wins. So a top-level `build.sourcemap` (set by the user or by a plugin `config` hook) applies to `client` only. To change maps for `nitro` and `ssr`, a plugin has to set `nitro.sourcemap` (for example through a Nitro module), or change the environment in `configEnvironment`.

Evidence:
- `N/_scan-watch.mjs:51` and `:98` (`sourcemap: ctx.nitro.options.sourcemap`).
- `N/_chunks/nitro.mjs:78` (`sourcemap: false` default).
- `V/chunks/node.js:38543-38556` (`getDefaultEnvironmentOptions`: `build: config.build`), `V/chunks/node.js:38784` (environment options merged over the defaults), `V/chunks/node.js:4553-4556` (only `null`/`undefined` override values are skipped).
- `configEnvironment` runs after the merge: `V/chunks/node.js:38785`.

Sentry relevance: a Sentry plugin that enables source maps with a top-level `build.sourcemap` in its `config` hook does not get server maps in Nitro plugin mode. Not confirmed in a build output (probe ticket).

### 10. A Vite plugin can carry a Nitro module

Nitro reads the user's Vite `plugins` (flattened and filtered by `apply`) and installs every `plugin.nitro` value as a Nitro module, before it creates the bundler config. So a Vite plugin can change Nitro options (for example `sourcemap`) or hook into `build:config` and `compiled`. Nitro warns if a plugin with a `nitro` field is added from another plugin's `config` hook, because Vite ignores plugins added there.

Evidence:
- `N/_chunks/nitro6.mjs:1068` (`ctx._pluginModules = (await flattenPlugins(...)).filter((p) => p.nitro)`), `:1079` (`createNitro`), `:1126` (`build:config`). Source: `NG/build/vite/plugin.ts:526-529`, `:616-629`.
- Type: `NG/build/vite/types.ts:18-20` (`interface Plugin { nitro?: NitroModule }`).
- Warning: `NG/build/vite/plugin.ts:96-105`.

Sentry relevance: this is a supported hook point for a Sentry Vite plugin to set Nitro's `sourcemap` and to run after Nitro's `compiled` hook (after preset output). It works in plugin mode and in CLI mode with the Vite builder, because `nitro build` still loads the user's Vite config.

## Open questions / for other tickets

- Host frameworks (ticket 11): TanStack Start and SolidStart 2 may register their own `buildApp` hooks or build environments before Nitro's `post` hook. Nitro then skips them (`isBuilt`) and reads their entry from `nitro-service.json`. Check which environments each host builds and in which order.
- Debug ID snippet in double-bundled `ssr` code (tickets 07, 14): does a snippet that a Sentry plugin injects in the `ssr` build survive into a `nitro` chunk next to a second snippet?
- Preset output after `compiled` (ticket 06): does any preset copy or rewrite `.output/server` files (and their maps) after the `nitro` Vite build ends? Then a `closeBundle` upload in the `nitro` environment sees pre-preset files.
- Dev mode (ticket 15): in dev, `buildStart`/`buildEnd` run only for `client` unless the plugin sets `perEnvironmentStartEndDuringDev` (https://vite.dev/guide/api-environment-plugins#per-environment-state-in-plugins). Not checked further here.
- SDK audit (ticket 17): these Sentry files reference the Environment API and are worth checking against findings 5, 6 and 9: `packages/bundler-plugins/src/rollup/index.ts`, `packages/nuxt/src/vite/viteServer.ts`, `packages/solidstart/src/vite/sourceMaps.ts`, `packages/tanstackstart-react/src/vite/nitroSourceMaps.ts`, `packages/tanstackstart-react/src/vite/sourceMaps.ts`.
- Vite 7 (rollup) vs Vite 8: not checked. Nitro branches on `ctx._isRolldown` (`NG/build/vite/bundler.ts:57`); the environment and builder logic above does not branch.

## Sources

- Vite 8.4.4 dist: `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/vite_8.4.4/package/dist/node/chunks/node.js`, `.../dist/node/cli.js`, `.../dist/node/index.d.ts`
- Nitro 3.0.261211-rc dist: `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/dist/_chunks/nitro6.mjs`, `.../dist/_scan-watch.mjs`, `.../dist/_build/common.mjs`, `.../dist/_build/vite.build.mjs`, `.../dist/_chunks/nitro.mjs`
- Nitro source: `/Users/sigridh/Documents/DEV/nitro-probes/_sources/git/nitro-v3/src/build/vite/{plugin,env,prod,bundler,services,build,types}.ts`, `.../src/build/virtual/services.ts`, `.../src/build/plugins/service-sourcemap.ts`
- https://vite.dev/guide/api-environment-plugins
- https://vite.dev/guide/api-environment-frameworks
