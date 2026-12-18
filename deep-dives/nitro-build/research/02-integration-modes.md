# Integration modes in Nitro v3: CLI, plugin, embedded

Ticket: [02-integration-modes](../issues/02-integration-modes.md)

## Scope and method

- Nitro `3.0.261211-rc`. I read the source in the `nitrojs/nitro` clone (shallow, HEAD `0008d73`, 2026-12-16, `package.json` says `3.0.261211-rc`). The clone is newer than the npm release, so I spot-checked the central claims in the published `dist` too. They match.
- Vite `8.4.4` (published `dist`), for how Vite merges environment config and orders plugins.
- Host packages: `@nuxt/nitro-server` 4.7.1 and 5.0.0-alpha.0, `@solidjs/start` 1.5.1 and 2.2.5, `@tanstack/react-start` 1.170.1, `vinxi` 0.5.11. Only to see which Nitro API each host calls. Tickets 10 and 11 own the details.
- No probes. Everything below comes from reading code and docs. "Not probed" marks claims that need a build to confirm.

Path roots used below (all read-only):

- `N` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources/git/nitro-v3`
- `ND` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/dist`
- `V` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/vite_8.4.4/package/dist/node/chunks/node.js`
- `NX5` = `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs`

## Answer

The three modes in `CONTEXT.md` mix two separate questions. One is **who starts Nitro and owns the config** (the `nitro` CLI, a Vite config, or a host framework). The other is **which builder bundles the server** (`rolldown`, `rollup`, `vite`, `rspack`, `bun`, or `false` for no bundling). The two do not line up one to one:

- `nitro build` does not always mean "Nitro drives the build". With a `vite.config` that contains the text `nitro(`, `nitro build` picks the `vite` builder and runs a full Vite app build. Nitro then creates the Nitro plugin itself and drops the one in the Vite config.
- `nitro dev` never runs Vite.
- "Embedded mode" is not its own build pipeline. The `nitro` CLI is a thin wrapper over the same `nitro/builder` calls a host uses. A host can also pass its own Nitro instance into `nitro/vite`, so it gets plugin mode with a host-owned instance. Nuxt 5 alpha does both, depending on a setting.
- There is a fourth entry point: the experimental Rsbuild plugin (`nitro/rsbuild`). There is also a fifth run style: `builder: false` (`nitro start` / `nitro serve`), which runs sources with no build step. Both are outside the map's scope, but they exist.

A more accurate model:

| Entry point (owner) | Config files read | Builder | Server bundling passes |
| --- | --- | --- | --- |
| `nitro build` (CLI) | `nitro.config.*`, `.nitrorc`, `package.json#nitro` | `rolldown` (default), `rollup`, `rspack`, `bun` | 1 |
| `nitro build` + `vite.config` with `nitro(` | as above, plus `vite.config.*` (Vite part only) | `vite` | services: 2, Nitro-only code: 1 |
| `vite build` with `nitro()` (plugin) | `vite.config.*` and `nitro.config.*` | `vite` | services: 2, Nitro-only code: 1 |
| Host calls `createNitro` + `build` (embedded) | host config, plus `nitro.config.*` at Nitro `rootDir` (c12) | any Nitro builder | 1 Nitro pass, plus whatever the host bundles first |
| Host calls `createNitro`, passes it to `nitro/vite` | host config | `vite` | as plugin mode |
| `rsbuild build` with `nitro/rsbuild` (experimental) | `rsbuild.config.*`, `nitro.config.*` | `rspack` via Rsbuild | services: 2 (from docs, not traced) |

"Services" are Vite server environments with their own entry, for example the `ssr` environment of a framework. Vite builds them to `.nitro/vite/services/<name>/`. The `nitro` environment then imports that output and bundles it again.

For a Sentry build plugin the main facts are:

1. The Vite `plugins` list reaches the server only with the `vite` builder. With `rolldown` or `rollup` (CLI or embedded) no Vite plugin runs on server code.
2. Nitro's `buildPlugins` option, which a Nitro module can push to, is the only plugin slot that every builder honors. With `vite` it reaches only the `nitro` environment, not the service environments.
3. Server source maps follow `nitro.options.sourcemap` in every mode. With `vite`, Nitro writes that value into the `nitro` and service environments. A top-level Vite `build.sourcemap` does not reach them.
4. The order of the Nitro hooks differs. Only `vite` fires `vite:compile:before`. `close` fires before `compiled` with `vite`, and after it with the CLI.

## Findings

### F1. The CLI selects the builder, and a text match on `vite.config` switches `nitro build` to Vite

The builder comes from, in order: the `builder` option (CLI `--builder` is an override), `NITRO_BUILDER`, then auto-detection. Auto-detection reads `vite.config.{ts,mts,cts,js,mjs,cjs}` in `rootDir` as text. If `vite` is installed and the file contains `nitro(`, a production build uses `vite`. Otherwise Nitro uses `bun` (when Nitro runs on Bun and neither `rolldown` nor `vite` is installed), else `rolldown`. In dev without `rolldown` and with no `rollupConfig` or `rolldownConfig`, it uses `builder: false`.

Evidence:
- `N/src/config/resolvers/builder.ts:12-109` (order), `:55-70` (Vite detection), `:119-133` (`content.includes("nitro(")`)
- Same code in the release: `ND/_chunks/nitro.mjs:393-470`
- `N/docs/1.docs/61.vite.md:216-224`, https://nitro.build/docs/vite#how-the-builder-is-selected
- `N/src/cli/commands/build.ts:43-55` (`--builder` goes in as a config override)

Sentry relevance: if a wrapper adds `nitro()` for the user and the literal text `nitro(` is not in `vite.config`, `nitro build` uses `rolldown` and silently skips every Vite plugin, Sentry's too. An SDK must read `nitro.options.builder`. The command name does not tell which pipeline runs.

### F2. `nitro build` with the `vite` builder replaces the user's `nitro()` plugin with its own instance

`viteBuild` sets `globalThis.__nitro_build__`, then calls Vite `createBuilder({ root, plugins: [nitroPlugin({ _nitro: nitro })] })`. Vite loads `vite.config` as usual. While the config loads, every `nitro()` call returns `[]`. The Nitro instance comes from the CLI's `createNitro`, which read `nitro.config`. From the Vite config, Nitro applies only the `vite` and `services` keys of the `nitro` key and of the inline options, and the Nitro modules of Vite plugins (the `nitro` key on a plugin object). Other inline options of `nitro({...})` and of the `nitro` key in the Vite config are not applied. Vite merges inline config after the file config, so Nitro's plugins come after all plugins of `vite.config`. In `vite build` they sit where the user put `nitro()`.

Evidence:
- `N/src/build/vite/build.ts:6-29`, `ND/_build/vite.build.mjs:4-16`
- `N/src/build/vite/plugin.ts:51-55` (`__nitro_build__` returns `[]`), `:515-568` (`providedNitro`, `applyInlineViteOptions`, `installModules(providedNitro, ...)`), `:740-747`
- `V:38686` (`config = mergeConfig(loadResult.config, config)`, file config first, inline second)
- `N/docs/1.docs/61.vite.md:36-38` ("`nitro build` works and runs the Vite build under the hood")

Not probed: the claim that inline `nitro({...})` options are ignored under `nitro build` comes from reading the code only.

Sentry relevance: Nitro options that an SDK passes inline to `nitro()` (for example `sourcemap: true`) apply with `vite build` but not with `nitro build`. Options that must hold in both cases belong in a Nitro module or `nitro.config`. Plugin order relative to Nitro also changes between the two commands.

### F3. `nitro dev` never runs Vite

With the `vite` builder set explicitly, `nitro dev` throws. With auto-detection, it warns that Vite plugins do not apply and falls back to `rolldown` (or `builder: false`).

Evidence:
- `N/src/build/vite/build.ts:7-9`
- `N/src/config/resolvers/builder.ts:60-69`
- `N/docs/1.docs/60.cli.md:29-31`, `N/docs/1.docs/61.vite.md:36-38`

Sentry relevance: in a Vite project, server code under `nitro dev` does not pass through any Vite plugin. Dev-time injection that depends on a Vite plugin is missing there.

### F4. Who owns the config, and which files are read

- **CLI.** c12 loads `nitro.config.*`, an rc file and the `nitro` key of `package.json` (`name: "nitro"`, `cwd: rootDir`). CLI flags (`--preset`, `--builder`, `--minify`) are overrides. `--envName` picks `$env.<name>` blocks.
- **Plugin mode.** Vite owns `vite.config`. Inside Vite's `config` hook, the `nitro:init` plugin calls `createNitro`, which loads `nitro.config` through c12 as well. The overrides are `{ dev: command === "serve", builder: "vite", rootDir: vite root, ...inline options merged over the vite.config "nitro" key }`. Inline options beat the `nitro` key, and both beat `nitro.config`. Vite's `.env.[mode]` files are loaded too.
- **Embedded.** The host passes a `NitroConfig` to `createNitro(config, opts)`. c12 still looks for `nitro.config` in the Nitro `rootDir`, because `createNitro` always goes through `loadOptions`. Nuxt 5 alpha passes only `compatibilityDate` and `dotenv` as load options.

Evidence:
- `N/src/config/loader.ts:61-70`, `:109-123` (c12 `name: "nitro"`, overrides from `configOverrides`, main, rc, `packageJson`)
- `N/src/cli/commands/build.ts:43-55`
- `N/src/build/vite/plugin.ts:79-87`, `:519-524`, `:540-558`
- `N/docs/1.docs/61.vite.md:80-121`
- `N/src/nitro.ts:20-25`
- `NX5:3342-3345`

Not probed: whether a `nitro.config` file in a Nuxt 5 project is picked up.

Sentry relevance: after `createNitro`, every mode gives a resolved `nitro.options`. A Nitro module therefore sees one config shape everywhere. A Vite plugin sees the Nitro instance only after Nitro's `config` hook (F8).

### F5. Bundler and number of passes

- **`rolldown` / `rollup` (CLI or embedded).** Nitro calls `rolldown.rolldown(config)` (or `rollup.rollup`) once and writes `.output/server`. Nitro's own plugins and `buildPlugins` go in `config.plugins`.
- **`vite` (plugin mode, or `nitro build` with Vite).** The `nitro:main` plugin's `buildApp` hook (`order: "post"`) builds every environment that has an input (client, `ssr`, other services) in stage 1. It then builds the `nitro` environment in stage 2. Services build to `.nitro/vite/services/<name>/` with `nitro/*` kept external. The `nitro` environment imports that output, so service code is bundled twice. Nitro's own plugins run as `build.rolldownOptions.plugins` (or `rollupOptions.plugins` on Rollup-based Vite) of the `nitro` environment only. Vite runs these after its core transforms and the user's normal plugins, and before `enforce: "post"` plugins.
- **`rspack` / `bun`.** Experimental. One pass in their own bundler.
- **`builder: false`.** No bundle. `nitro build` is "not supported yet" there.

Evidence:
- `N/src/build/build.ts:20-52` (builder switch)
- `N/src/build/rolldown/build.ts:7-18`, `N/src/build/rolldown/prod.ts:26-32`
- `N/src/build/vite/plugin.ts:338-344`, `N/src/build/vite/prod.ts:31-54` (stage 1), `:113-119` (stage 2)
- `N/src/build/vite/env.ts:19-35` (`nitro` env gets `bundlerConfig` as `rollupOptions` / `rolldownOptions`), `:88-99` (service env output dir, `external: [/^nitro(\/|$)/]`)
- `N/src/build/vite/services.ts:30-32` (prod import path of a service), `N/src/build/plugins/service-sourcemap.ts:4-7` ("bundled a second time into the server")
- `V:35427-35436` (`vite:rollup-options-plugins` takes `environment.config.build.rolldownOptions.plugins`), `V:34865-34935` (it sits in `buildPlugins.pre`, after `normalPlugins`, before `postPlugins`)
- `N/docs/3.config/8.build.md:32` (`builder: false`)

Sentry relevance: with `vite`, framework SSR code goes through two bundles. The final map chains back to sources only if Nitro loads the intermediate maps (`nitro:service-sourcemap`, active only when `nitro.options.sourcemap` is on). Code a Vite plugin injects into the `ssr` environment is re-bundled by the `nitro` environment.

### F6. Which user plugins reach the server build

| Plugin slot | CLI `rolldown`/`rollup` | `vite` (plugin mode or `nitro build`) | `rspack` / `bun` | `builder: false` |
| --- | --- | --- | --- | --- |
| Vite `plugins` | no | yes, every environment (client, services, `nitro`) unless the plugin filters with `applyToEnvironment` / `apply` | no | no |
| `rolldownConfig` / `rollupConfig` (incl. `plugins`) | yes, merged with `defu` (user first) | yes, merged into the `nitro` environment only (both keys, for compatibility) | a documented subset | no |
| `buildPlugins` | yes (`enforce: "pre"` before Nitro's plugins, others after) | yes, `nitro` environment only, as bundler plugins | yes, with hook limits | yes, `resolveId`/`load`/`transform` only |
| `build:config` hook (mutate the config) | yes | yes, the object later becomes the `nitro` environment options | yes | no |
| Nitro modules (`modules`, `modules/` dir) | yes | yes, plus Vite plugins with a `nitro` key | yes | yes |

Evidence:
- `N/src/build/rolldown/config.ts:33-38`, `:83-87`
- `N/src/build/vite/bundler.ts:57-86` (Rolldown branch merges `rolldownConfig` and `rollupConfig`), `:96-125` (Rollup branch)
- `N/src/build/plugins.ts:93-99` (`withBuildPlugins` ordering)
- `N/src/types/config.ts:887-899`, `N/src/types/build.ts:21-37`
- `N/docs/3.config/8.build.md:39` (`builder: false` ignores `rollupConfig`, `rolldownConfig` and `build:config` plugins), `:58-94` (`buildPlugins`), `:70-71` (Vite: Vite transforms run first, `nitro` environment only)
- `N/src/build/vite/plugin.ts:526-529`, `:564-568` (Vite plugin `nitro` key becomes a Nitro module), `N/src/build/vite/types.ts:18-20`
- `N/src/nitro.ts:76` (`installModules` in `createNitro`)

Sentry relevance: a Nitro module that pushes to `nitro.options.buildPlugins` reaches the server bundle with every builder. It does not see service code before the second bundle. For code that must go into the SSR environment's own bundle, only a Vite plugin works, and only with `vite`.

### F7. Nitro build hooks and their order per mode

CLI (`nitro build`, `rolldown`), from `cli/commands/build.ts` and `rolldown/*`:

1. `createNitro`: hooks from config, modules installed
2. `prepare` (clean output)
3. `copyPublicAssets`
4. `prerender`: `prerender:routes`, `prerender:config`, `prerender:init`. A second Nitro instance with preset `nitro-prerender` builds first and fires its own `build:before`, `build:config` and `compiled`.
5. `build:before`, then `build:config` (and the deprecated `rollup:before` through a shim)
6. Rolldown bundles and writes `.output/server`
7. `compiled`
8. `close` (CLI calls `nitro.close()`)

`vite` builder (plugin mode, or `nitro build` with Vite):

1. Vite `config` hook of `nitro:init`: `createNitro` (modules), then `build:before`, then `build:config`. This runs before Vite resolves its config and before any environment builds.
2. Vite `buildApp` `pre`: `prepare`
3. Vite `buildApp` `post`: build client, `ssr` and services
4. `copyPublicAssets`, `prerender`
5. `vite:compile:before`
6. Build of the `nitro` environment (writes `.output/server`)
7. `close`
8. `compiled`

Differences that matter:
- `vite:compile:before` fires only with `vite`.
- `close` comes before `compiled` with `vite`, and after it with the CLI.
- `build:config` comes before the client build with `vite`, and after prerender with the CLI.
- `rollup:before` still fires for `rollup`, `rolldown` and `vite`, but not for `rspack` and `bun`.

Evidence:
- `N/src/cli/commands/build.ts:56-63`
- `N/src/build/rolldown/build.ts:12-17`, `N/src/build/rolldown/prod.ts:26-49`
- `N/src/build/vite/plugin.ts:463-473` (`nitro:prepare`), `:616-628` (`build:before`, `build:config`)
- `N/src/build/vite/prod.ts:91-125`; release: `ND/_chunks/nitro6.mjs:259-265`, `:1124-1126`
- `N/src/nitro.ts:30`, `:90-117` (`rollup:before` shim)
- `N/src/types/hooks.ts:9-47`
- `N/src/prerender/prerender.ts:60-83`
- `N/src/build/rsbuild/_env.ts:95-100` (Rsbuild fires `build:before` / `build:config` from `modifyRspackConfig`)

Sentry relevance: `@sentry/nitro` uploads in `compiled` (`/Users/sigridh/.t3/worktrees/sentry-javascript/1362bcd0-a6e90d4864f0cb39/packages/nitro/src/sourceMaps.ts:20`). That point exists in every mode, after the server output is written. Code that relies on `close` running after the upload breaks with `vite`. Each prerender build fires the build hooks again on its own instance.

### F8. Vite hooks per mode

- CLI or embedded with `rolldown` / `rollup`: no Vite hook runs for the server.
- `vite`: the full Vite app build runs (`config`, `configEnvironment`, `configResolved`, `buildApp`, then the per-environment build hooks, through `writeBundle` and `closeBundle`). The `nitro` environment builds last. Its `renderChunk`, `generateBundle` and `writeBundle` see the final `.output/server` chunks, before Nitro's `close` and `compiled`.
- Nitro's `buildApp` runs with `order: "post"` and builds every environment itself. User `buildApp` hooks with the default order run first.
- Other plugins get the Nitro instance through `plugins.find(p => p.name === "nitro").api.nitro`. It is set only after the `config` hook of `nitro:init` runs.
- Nitro reads Vite plugins with a `nitro` key from the user config before Vite runs `config` hooks. If another plugin's `config` hook adds such a plugin, Vite ignores it, and Nitro warns.

Evidence:
- `N/src/build/vite/plugin.ts:73-128` (`nitro:init`), `:96-105` (warning), `:338-344`, `:346-387` (`generateBundle` on every environment)
- `N/src/build/vite/_api.ts:8-15`, `N/docs/1.docs/61.vite.md:162-188`

Sentry relevance: a Sentry Vite plugin can read `nitro.options` (output dir, sourcemap, preset) from `configResolved` on. Its `writeBundle` on the `nitro` environment runs before preset `compiled` hooks, which may still change `.output`.

### F9. What "plugins without Environment API support" means in practice

Nitro sets `builder.sharedConfigBuild: true`. With that, Vite resolves the config once and builds each environment from its own `environments.<name>.build`. Vite fills each environment's options as `mergeConfig(top-level, environments.<name>)` after all `config` hooks ran. This has four effects:

1. A plugin that changes the top-level `config.build` in `configResolved` has no effect on any environment build. The docs name `@vitejs/plugin-legacy` (nitrojs/nitro#3697).
2. A change to the top-level `build` in a `config` hook reaches an environment only where that environment does not set the key. Nitro sets `sourcemap`, `minify`, `rollupOptions` / `rolldownOptions`, `emptyOutDir` and `copyPublicDir` on the `nitro` environment, and `sourcemap`, `minify` and `outDir` on service environments. So the top-level `build.sourcemap` does not reach the server. `nitro.options.sourcemap` decides it (default `false`).
3. All environments share one resolved config, so they also share the same plugin instances. Plugin state must be keyed by `this.environment`.
4. Turning `sharedConfigBuild` off is not supported. The build passes, but the server output misses the SSR renderer and services.

Evidence:
- `N/docs/1.docs/61.vite.md:190-196`, https://nitro.build/docs/vite#plugins-without-environment-api-support
- `N/src/build/vite/plugin.ts:305-307`, `ND/_chunks/nitro6.mjs:944`
- `V:36068-36085` (re-resolves config per environment only when `sharedConfigBuild` is off, else reuses `config`)
- `V:38764-38781` (environment options = `mergeConfig(defaults from top-level, environments[name])`)
- `N/src/build/vite/env.ts:22-35`, `:88-99`
- `N/src/config/defaults.ts:79` (`sourcemap: false`)

Not probed: effect 2 for `sourcemap`.

Sentry relevance: a Sentry Vite plugin that turns on maps through the top-level `build.sourcemap` gets client maps only. Server maps in a Nitro Vite app need `nitro.options.sourcemap` (Nitro config or Nitro module), or an `environments.nitro` change that runs after Nitro's.

### F10. Embedded mode reuses the CLI pipeline, and hosts in scope differ

`nitro/builder` exports `createNitro`, `loadOptions`, `prepare`, `copyPublicAssets`, `prerender`, `build`, `createDevServer`. The CLI `build` command calls exactly these, in that order. Embedded mode is therefore the same pipeline with a host owning the config and the order of the steps. The hosts in scope:

- **Nuxt 5.0.0-alpha.0** (nitro `^3.0.261211-rc`). It calls `createNitro`. Then either:
  - It runs a separate Nitro `build(nitro)` on Nuxt `build:done`. That is embedded mode, and the Vite SSR output gets bundled again.
  - Or it passes the instance to `nitro({ _nitro, services: { ssr } })` from `nitro/vite`. That is plugin mode with a host-owned instance.

  `usesNitroViteEnvironment` picks the path from `useServerBuild(nuxt).buildsSeparately`. With the Vite environment path, a non-`vite` builder request reports diagnostic `NUXT_B9008`.
- **SolidStart 2.2.5, TanStack Start 1.170.1.** They do not import Nitro. The user adds `nitro()` to `vite.config`, which is plugin mode.
- **Nuxt 4.7.1, SolidStart 1.5.1 (vinxi 0.5.11).** They use nitropack v2. Ticket 09 covers them.

Evidence:
- `N/src/builder.ts:1-31`, `N/src/cli/commands/build.ts:43-63`
- `NX5:10`, `:24` (imports `nitro/builder` and `nitro/vite`), `:40-42`, `:568-603`, `:1137-1157`, `:2838`, `:2990-2992`
- `N/src/build/vite/types.ts:23-28` (`_nitro`: "for frameworks that create Nitro themselves")
- `grep` for `nitro` imports in `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/_solidjs_start_2.2.5/package/dist` and `.../_tanstack_start-plugin-core/package/dist` found no Nitro import, only comments and a `nitro:preview` name check
- `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/vinxi_0.5.11/package/package.json` (`nitropack ^2.11.10`)

Sentry relevance: in v3, "Nuxt" is not one mode. The same Nuxt 5 app can run a separate Nitro pass or a Vite `nitro` environment, so an SDK must branch on what Nitro reports (`nitro.options.builder`) and not on the framework name.

### F11. Modes that `CONTEXT.md` does not list

- **Rsbuild plugin** (`nitro/rsbuild`, experimental, Rsbuild 2.3+). Rsbuild owns the build. Nitro adds a `nitro` environment and bundles it with the `rspack` builder config. Nitro options come from `nitro()` or `nitro.config`. `nitro build` does not auto-detect it.
- **No build step** (`builder: false`). `nitro dev`, `nitro start` / `nitro serve` and prerendering can run the sources in an env-runner worker. `buildPlugins` run there with `resolveId`, `load` and `transform` only.

Evidence:
- `N/src/build/rsbuild/plugin.ts:38-130`, `N/docs/1.docs/61.rsbuild.md:11-47`, `/Users/sigridh/Documents/DEV/nitro-probes/_sources/npm/nitro_3.0.261211-rc/package/package.json:47` (export `./rsbuild`)
- `N/docs/3.config/8.build.md:32-40`, `:73`
- `N/src/config/resolvers/builder.ts:101-108`

Sentry relevance: low for now, because both are experimental and outside the map's scope. With `builder: false` in production (`nitro start`), there is no output to inject debug IDs into or upload maps from.

## When the difference matters

For a user:
- The same app can take different pipelines with `nitro build` and `vite build`. This happens when the builder is set explicitly, or when `nitro(` is not literally in `vite.config` (F1, F2).
- Vite plugins never touch server code under `nitro dev` (F3).
- Server source maps follow `nitro.options.sourcemap` in every mode. Vite's `build.sourcemap` covers the client only (F9).

For a build tool such as a Sentry plugin:
- Pick the slot by builder, not by command. A Nitro module (with `buildPlugins`, `build:config` and `compiled`) runs in every mode. A Vite plugin covers the server only with `vite`, but it is the only way into service environments.
- With `vite`, SSR code goes through two bundles (F5). Any per-chunk work (debug ID injection, map rewrite) can see the same code twice.
- Do not depend on the order of `close` and `compiled` (F7).

## Open questions / for other tickets

- **03 / 04 / 07.** A user Vite plugin's `renderChunk` runs for the `ssr` chunks and again for the `nitro` chunks that contain them. Does a Sentry debug ID snippet end up twice in `.output/server`, and does `nitro:service-sourcemap` keep the chain intact when a plugin changed the intermediate files?
- **04.** `nitro:service-sourcemap` only loads intermediate maps when `nitro.options.sourcemap` is on. What happens when a service environment has maps but Nitro does not?
- **06 / 07.** Preset `compiled` hooks (Vercel, Cloudflare) run in the same hook as the Sentry upload. Which runs first, and does a preset move or copy `.output/server` after a Vite `writeBundle` saw it?
- **10.** Which setting drives `useServerBuild(nuxt).buildsSeparately` in Nuxt 5, and what is the default? Does `createNitro` in Nuxt pick up a stray `nitro.config`?
- **12 (probe).** Confirm F2: inline `nitro({ sourcemap: true })` is ignored under `nitro build`, and Nitro's plugin order changes.
- **12 (probe).** Confirm F9: a top-level `build.sourcemap: true` gives no server maps when Nitro's `sourcemap` is off.
- **16.** The prerender instance fires `build:before`, `build:config` and `compiled` on its own. `@sentry/nitro` already skips preset `nitro-prerender`. Do other hook users?
- **Map, "Not yet specified".** On Rollup-based Vite (Vite 7), `bundler.ts` takes the Rollup branch (`@rollup/plugin-alias`, `@rollup/plugin-inject`, `sourcemapExcludeSources: true`). Worth a ticket if Vite 7 stays in scope.
- **Map scope.** The Rsbuild plugin is a fourth entry point (F11). Decide whether it stays out of scope.
