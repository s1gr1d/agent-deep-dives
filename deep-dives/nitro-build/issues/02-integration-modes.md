# What differs between CLI mode, plugin mode and embedded mode in Nitro v3?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

For Nitro v3, compare CLI mode, plugin mode and embedded mode (see `CONTEXT.md`):

- Who owns the config? Which config file is read?
- Which bundler builds the server code, and how many bundling passes run?
- Which user plugins (Vite plugins, rollup plugins, Nitro modules) apply to the server build in each mode?
- Which Nitro hooks and which Vite hooks fire in each mode?
- What do the "plugins without environment API support" docs mean in practice?

When is the difference relevant for a user, and for a tool that hooks into the build (like a Sentry build plugin)?

## Starting points

- https://nitro.build/docs/cli#nitro-build
- https://nitro.build/docs/vite#plugins-without-environment-api-support
- `_sources/git/nitro-v3/src/build/`, `src/vite/` (or similar)

## Answer

The three modes mix two questions: who owns the config (`nitro` CLI, a Vite config, a host) and which builder bundles the server (`rolldown`, `rollup`, `vite`, `rspack`, `bun`, `false`). They do not line up one to one.
- `nitro build` switches to the `vite` builder when `vite.config` contains the text `nitro(`. It then runs a full Vite build with its own Nitro plugin and drops the user's inline `nitro()` options. `nitro dev` never runs Vite.
- Embedded mode is the CLI pipeline (`nitro/builder`) called by a host. Nuxt 5 alpha uses it either as a separate Nitro pass or by passing its instance into `nitro/vite`. SolidStart 2 and TanStack Start use plain plugin mode.
- Only with `vite` do Vite plugins reach server code. Service (SSR) code is bundled twice there. `buildPlugins` is the one slot every builder honors (with `vite`, only the `nitro` environment). Server maps follow `nitro.options.sourcemap`, not Vite's top-level `build.sourcemap`.
- Hook order differs: `vite:compile:before` is Vite-only, and `close` fires before `compiled` with `vite` but after it with the CLI.
- `CONTEXT.md` mismatch: there is also an experimental Rsbuild plugin mode and a no-build mode (`builder: false`).

Findings: [../research/02-integration-modes.md](../research/02-integration-modes.md)
