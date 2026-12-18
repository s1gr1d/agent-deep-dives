# Nitro build-side glossary

**Nitro**: the server engine (`nitro` v3, `nitropack` v2). It builds server code into a deployable `.output`.

**Integration mode**: who starts Nitro and owns its config. It does not say which bundler runs (see **Builder**). There are three:

- **CLI mode**: `nitro build` / `nitro dev`. Nitro owns the config and drives the build.
- **Plugin mode**: `nitro()` from `nitro/vite` inside a Vite config. Vite owns the build, and Nitro takes part through Vite environments.
- **Embedded mode**: a host framework calls Nitro's programmatic API (`createNitro`, `build`) from its own build.

**Builder**: the bundler that produces the final server output: `rolldown`, `rollup`, `vite`, and others. It is a separate choice from the integration mode. For example, CLI mode can use the `vite` builder.

**Host framework**: a framework that starts Nitro for its server build (Nuxt, SolidStart, TanStack Start).

**Standalone**: Nitro used without a host framework, in CLI mode or plugin mode.

**Preset**: the Nitro deploy target that shapes `.output` (in scope: `node-server`, `vercel`, `cloudflare-module`).

**Double bundling**: server code that one bundler builds and a second bundler then bundles again, for example a Vite SSR environment output that Nitro bundles again.

**Probe**: a small throwaway app, built to look at real build output.

**SDK implication**: a gap, risk or opportunity in a Sentry SDK that a finding shows. It is sharp enough to become a GitHub issue.

**Tier**: the priority class of an SDK implication, from P0 (fix first) to P3 (docs, opportunities, internal items). One entry in a tier is one fix with one "done" state.
