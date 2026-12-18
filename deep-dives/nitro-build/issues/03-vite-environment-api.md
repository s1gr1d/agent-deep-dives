# How does plugin mode use the Vite Environment API?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

In plugin mode, which Vite environments does Nitro create or use (`client`, `ssr`, `nitro`, others)? What is the build order (`builder.buildApp`, `buildApp` hook)? Which environment holds the final server code? How do `applyToEnvironment`, `perEnvironmentPlugin` and `sharedDuringBuild` change where a user Vite plugin (for example a Sentry Vite plugin) runs, and how many times it runs?

## Starting points

- https://vite.dev/guide/api-environment-frameworks (and the other Environment API pages)
- `_sources/npm/vite_8.4.4`, `_sources/git/nitro-v3`

## Answer

Plugin mode adds the environments `nitro`, one per service (usually `ssr`), and `client`. Nitro forces `builder.sharedConfigBuild: true`, so all environments share one config and one instance of each plugin. Because of this, `sharedDuringBuild` has no effect under Nitro. The `nitro:main` `buildApp` hook (order `post`) builds the other environments in key order (typically `ssr`, `client`), then builds `nitro` last. After that it runs `nitro.close()` and the `compiled` hook, where presets write their output. The `nitro` environment writes the final server code to `.output/server/index.mjs`. The `ssr` output goes to `node_modules/.nitro/vite/services/ssr/`, and the `nitro` build bundles it again. `nitro:service-sourcemap` chains the maps.

A user plugin without `applyToEnvironment` runs its build hooks once per environment (usually 3 times), and it keeps one shared state. Use `applyToEnvironment` or `perEnvironmentPlugin` to limit it to some environments. Nitro sets `build.sourcemap` on the `nitro` and service environments (default `false`), so a top-level `build.sourcemap` reaches `client` only. A Vite plugin can carry a `nitro` module to change Nitro options.

Findings: [../research/03-vite-environment-api.md](../research/03-vite-environment-api.md)
