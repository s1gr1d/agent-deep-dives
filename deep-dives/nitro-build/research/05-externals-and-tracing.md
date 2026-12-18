# 05: How Nitro decides what to bundle and what to trace into `node_modules`

Ticket: [05-externals-and-tracing](../issues/05-externals-and-tracing.md)

Sources (read-only):

- `~/Documents/DEV/nitro-probes/_sources/git/nitro-v3` at `0008d73a` (version `3.0.261211-rc`). The npm package `nitro_3.0.261211-rc` has the same code (spot-checked in `dist/_build/common.mjs`).
- `~/Documents/DEV/nitro-probes/_sources/git/nitro-v2` at `ba32ed77` (version `2.14.0`).
- `~/Documents/DEV/nitro-probes/_sources/npm/nf3_0.4.4/` (new: `npm pack nf3@0.4.4`, the version in the Nitro v3 lockfile).
- `~/Documents/DEV/nitro-probes/_sources/npm/_vercel_nft/` (`@vercel/nft` 1.11.23).
- nf3 history on GitHub (`unjs/nf3`).

Paths below use `$SRC` for `/Users/sigridh/Documents/DEV/nitro-probes/_sources` and `$REPO` for `/Users/sigridh/.t3/worktrees/sentry-javascript/1362bcd0-a6e90d4864f0cb39`.

## Answer

The two major versions do the opposite thing by default.

- **Nitro v3 bundles almost everything in a production build.** It keeps a dependency external only if the package name is in a fixed list (native packages and "non-bundleable" packages, from nf3) or in the user's `traceDeps`. nf3 then traces those few packages and their dependencies with `@vercel/nft` into `<serverDir>/node_modules`. For a typical app, `.output/server/node_modules` is small or absent.
- **Nitro v2 externalizes every `node_modules` package** that Node can import, except the ones in `externals.inline` and Nitro's own runtime dependencies. It traces all of them with `@vercel/nft` into `.output/server/node_modules`.
- **Dev and prerender keep dependencies external in both versions.** They do not trace. They import dependencies from the project's own `node_modules`.
- **Worker presets (`cloudflare-module`) bundle everything in both versions** (`node: false`, `noExternals: true`). They write no `node_modules`.

For Sentry, this means a production build on Nitro v3 inlines the libraries that OTel would patch (`pg`, `express`, `ioredis`, ...). `require-in-the-middle` and `import-in-the-middle` never see them. Sentry's build-time orchestrion transform can see them, because it runs on the inlined source. On Nitro v2 the reverse is true by default.

## Findings: Nitro v3

### F1. The externals plugin runs only for Node targets, and trace mode is off in dev and prerender

`baseBuildPlugins` adds `nitro:externals` only when `node` is true and `noExternals` is not `true`. Trace mode is `false` in dev and for the `nitro-prerender` preset. Otherwise trace mode writes into `output.serverDir`. The include list is `traceDeps`. The exclude list is the `noExternal` patterns (see F4).

Evidence: `$SRC/git/nitro-v3/src/build/plugins.ts:61-78`; defaults `node: true`, `traceDeps: []` at `$SRC/git/nitro-v3/src/config/defaults.ts:78-80`.

Sentry relevance: The bundle-vs-external decision differs between `nitro dev`, prerender and `nitro build`. Instrumentation that works in dev (external deps) can fail in production (inlined deps), and the reverse.

### F2. In production, only packages that match the trace pattern become external. All other packages are bundled

In trace mode, `resolveTraceDeps` builds one regular expression from `NodeNativePackages`, `NonBundleablePackages` and the user's `traceDeps`. The pattern matches a bare id or a path segment after `node_modules/` (`(?:^|[/\\]node_modules[/\\])(?:names)(?:[/\\]|$)`). The `resolveId` handler returns the normal resolution (bundle) for every id that does not match. A match becomes an external with a placeholder id `nitro:traced/<n>/<importId>`. If the pattern is empty, the plugin has no hooks and bundles everything.

Evidence: `$SRC/git/nitro-v3/src/build/plugins/externals.ts:28-49` (filter), `:81-85` (no pattern, no hooks), `:145-148` (no match, bundle), `:156-183` (match, external placeholder), `:302-361` (`resolveTraceDeps`, pattern at `:356`). Docs: "In a production build Nitro already bundles almost everything: only native or otherwise non-bundleable packages and the ones listed in `traceDeps` stay external", `$SRC/git/nitro-v3/docs/3.config/8.build.md:379`.

Sentry relevance: `@sentry/node`, `@sentry/core`, all `@opentelemetry/*` packages and all libraries that OTel patches are bundled into `_libs/*.mjs` chunks by default. OTel's `require`/`import` hooks cannot patch a library that is inside a chunk.

### F3. The built-in list comes from nf3 and Nitro bundles a frozen copy of it

`nf3/db` exports three lists. `NodeNativePackages` has about 130 names (`sharp`, `better-sqlite3`, `pg-native`, `@sentry/profiling-node`, `@datadog/pprof`, bundler tools, ...). `NonBundleablePackages` has 22 names: `youch`, `pg-native`, `typeorm`, `prisma`, `@prisma/client`, `@sentry/tanstackstart-react`, `dd-trace`, `newrelic`, `applicationinsights`, `@vercel/node`, `puppeteer`, `playwright`, `playwright-core`, `puppeteer-core`, `vscode-oniguruma`, `tslib`, `css-tree`, `csso`, `coderaft`, `@highlight-run/node`, `import-in-the-middle`, `require-in-the-middle`. `FullTracePackages` (copy all files, not only traced files) has `usb`, `sodium-native`, `aws-crt`, `youch`, `md4x`, `coderaft`.

`nf3` is a devDependency of `nitro`. The published `nitro` package inlines the lists into its own dist. A newer `nf3` in the user's install does not change them. Only a new Nitro release does.

Evidence: `$SRC/npm/nf3_0.4.4/package/dist/db.mjs:1`; inlined copy at `$SRC/npm/nitro_3.0.261211-rc/package/dist/_build/common.mjs:16960-16994`; `"nf3": "^0.4.4"` under `devDependencies` at `$SRC/npm/nitro_3.0.261211-rc/package/package.json:146`.

Sentry relevance: `import-in-the-middle` and `require-in-the-middle` stay external, so OTel's hooks load from real files. The libraries they should patch are not in the list (F2). `@sentry/node` is not in the list.

### F4. nf3 history: `@sentry/node`, `@sentry/nuxt` and `@opentelemetry/instrumentation` were in the list and were removed

nf3 PR #21 (from issue #20, filed for getsentry/sentry-javascript#19142) added `@sentry/node`, `@sentry/node-core`, `@sentry/nuxt` and `@sentry/tanstackstart-react`. PR #23 ("only keep tested packages") removed all of them except `@sentry/tanstackstart-react`. It also removed `@opentelemetry/instrumentation`, `pg`, `mysql2`, `mongodb`, `redis`, `mongoose`, `knex`, `graphql`, `fastify`, `@nestjs/core`, `pino`, `winston` and others. Commit `16cc5ac` later added `import-in-the-middle`, `require-in-the-middle` and `@highlight-run/node`.

Evidence: https://github.com/unjs/nf3/issues/20, https://github.com/unjs/nf3/pull/21, https://github.com/unjs/nf3/pull/23 (commit `4914afb`, diff of `src/db.ts`), https://github.com/unjs/nf3/commit/16cc5ac.

Sentry relevance: Nitro v3 does not keep the Sentry Node SDK external by design. Only `@sentry/tanstackstart-react` stays external, because its Vite plugin export broke the bundle. An SDK that needs to load from `node_modules` must add itself to `traceDeps`. The Nuxt SDK does this for `@sentry/server-runtime-injection` (`$REPO/packages/nuxt/src/vite/utils.ts:252-266`).

### F5. `noExternals` forces bundling, `traceDeps` forces tracing, and `!pkg` removes a built-in

The exclude patterns (always bundle) are: `.ts`/`.tsx` files, ids that start with `\0`, `#`, `~`, `.` or `virtual:`, the Nitro package dir, `rootDir`, `buildDir` and `scanDirs` (each without a nested `node_modules`), `.wasm` files, and the user's `noExternals` array. Exclude wins over include. `traceDeps` accepts names, RegExps, `!pkg` (remove a built-in) and `pkg*` (full trace). User names (not bare `@scope` prefixes) also go to `traceInclude`, so nf3 copies them even when no import of them is seen.

Evidence: `$SRC/git/nitro-v3/src/build/config.ts:71-97`; `$SRC/git/nitro-v3/src/build/plugins/externals.ts:39-49`, `:314-353`; docs `$SRC/git/nitro-v3/docs/3.config/8.build.md:373-437` (also: "In Nitro 2 this option was `externals.inline`").

Sentry relevance: A Sentry build integration can move a library either way. `traceDeps: ['pg']` keeps `pg` external for OTel. `noExternals: ['pg']` keeps it bundled for a build-time transform. A user setting can undo either choice.

### F6. Unresolvable native imports are externalized by name and force-traced

If the bundler cannot resolve a bare import and the name matches the trace pattern, the plugin externalizes it by name and adds it to the force-trace set. nf3 then resolves it from the packages that declare it (`traceIncludeRoots`: package roots in the module graph plus the app's direct dependencies). This is for pnpm layouts where a native dependency is not reachable from the importer.

Evidence: `$SRC/git/nitro-v3/src/build/plugins/externals.ts:123-143`, `:215-231`; option docs at `$SRC/npm/nf3_0.4.4/package/dist/_chunks/types.d.mts:66-90`.

Sentry relevance: Not directly relevant, except for `@sentry/profiling-node` (a native package in the list): it stays external and nf3 traces it even under pnpm.

### F7. What `<serverDir>/node_modules` contains (v3)

At `buildEnd`, nf3 `traceNodeModules` runs `@vercel/nft` from the resolved files of the externalized imports, with `exportsOnly: true` and the export conditions without `require`/`import`/`default`. It copies only the files that nft finds (or all files for full-trace packages). Transitive dependencies of an external package are traced too. They are not bundled. If two versions of a package are traced, nf3 writes each one to `node_modules/.nf3/<name>@<version>` and links one at `node_modules/<name>`. With `writePackageJson: true`, nf3 writes `<serverDir>/package.json` (`name: "traced-node-modules"`, the traced packages as `dependencies`). If nothing matched, the hook returns early and writes nothing. In `renderChunk`, Nitro replaces each placeholder with the bare name (hoisted version) or a relative path into `.nf3/` (other versions).

Evidence: `$SRC/git/nitro-v3/src/build/plugins/externals.ts:201-266` (`buildEnd`, `writePackageJson: true` at `:239`), `:268-298` and `:398-413` (placeholder rendering); `$SRC/npm/nf3_0.4.4/package/dist/_chunks/trace.mjs:1` (`exportsOnly:!0`, `traced-node-modules`, `.nf3/`); layout rules in `$SRC/npm/nf3_0.4.4/package/README.md` ("Output Layout").

Sentry relevance: An external package brings its whole dependency tree as real files. Example: `@sentry/tanstackstart-react` is external, so nft traces `@sentry/node`, `@sentry/core` and OTel into `node_modules`. If app code also imports `@sentry/node` directly, that import is bundled, and the server has two copies. This is inferred from code, not probed.

### F8. Plugin mode (Vite): the `nitro` environment bundles, and SSR service environments stay external until Nitro bundles them

In a production build, the `nitro` Vite environment sets `resolve.noExternal: true` ("production build is standalone"). The same `nitro:externals` plugin from `baseBuildPlugins` still runs in that environment, so F2 applies. Service environments (for example `ssr`) keep Vite's default externals. The `nitro` environment then bundles their output again, and their bare imports go through `nitro:externals`. Vitest drops `nitro:externals`. In dev, `noExternal` is a short list, so Vite externalizes `node_modules` dependencies and the dev runner loads them natively.

Evidence: `$SRC/git/nitro-v3/src/build/vite/env.ts:36-45` (nitro env), `:80-104` (service env); `$SRC/git/nitro-v3/src/build/vite/bundler.ts:24-27`; `$SRC/git/nitro-v3/src/build/vite/_require-externals.ts:7-18` ("Service environments (e.g. SSR) keep their dependencies external, and Nitro bundles them in its own build").

Sentry relevance: In plugin mode, a dependency goes through two builds. A transform that runs only in the `ssr` environment never sees dependency code, because that environment keeps it external. A build-time instrumentation transform must run in the `nitro` environment (or in Nitro's `rollupConfig`/`rolldownConfig`).

### F9. Dev and prerender externalize with absolute `file://` ids, except files Node cannot import

With trace mode off, every id that is not excluded and resolves to a file becomes an external with an absolute `file://` URL. A `.js` file with ESM syntax outside a `"type": "module"` scope is bundled, because Node cannot import it.

Evidence: `$SRC/git/nitro-v3/src/build/plugins/externals.ts:185-198`, `:543-562`.

Sentry relevance: In `nitro dev` and during prerender, OTel hooks can patch dependencies, because they load from the project's `node_modules`. A dev check of an integration does not prove that it works in a production build.

### F10. Presets: `node-server` and `vercel` trace, `cloudflare-module` bundles all

`node-server` sets no externals options, so F2 applies, with output in `.output/server/node_modules`. `vercel` sets `serverDir` to `.vercel/output/functions/__server.func`, so traced packages go to `__server.func/node_modules`. `cloudflare-module` extends `base-worker` (`node: false`, `noExternals: true`), so the externals plugin does not run.

Evidence: `$SRC/git/nitro-v3/src/presets/node/preset.ts:4-16`; `$SRC/git/nitro-v3/src/presets/vercel/preset.ts:28-31`; `$SRC/git/nitro-v3/src/presets/_nitro/base-worker.ts:6-8`; `$SRC/git/nitro-v3/src/presets/cloudflare/preset.ts:125-130`.

Sentry relevance: On Cloudflare, only a build-time transform or a library's own `diagnostics_channel` events can instrument dependencies. Runtime module hooks have no module to patch.

## Findings: source maps of dependency code (v3 and v2)

### F11. Bundled dependency code gets an empty map when its chunk has only `node_modules` sources

Nitro puts `node_modules` code into `_libs/<pkg>.mjs` chunks (Rolldown `codeSplitting` group, Rollup `manualChunks`). With `sourcemap: true` in a production build, `nitro:sourcemap` runs with `minify` on by default (`experimental.sourcemapMinify`). It removes `sourcesContent` and `x_google_ignoreList`. If every entry of `sources` contains `node_modules`, it sets `mappings` to `""`. Chunks that mix app code and library code keep their mappings. All builders also set `sourcemapIgnoreList` for `node_modules` ids. The `sourcemap` default is `false` in v3.

Evidence: `$SRC/git/nitro-v3/src/build/plugins/sourcemap.ts:11-17`, `:48-68`; `$SRC/git/nitro-v3/src/build/plugins.ts:80-88`; `$SRC/git/nitro-v3/src/build/chunks.ts:13-18`, `:44-56`, `:74-86`; `$SRC/git/nitro-v3/src/build/vite/bundler.ts:53`; `$SRC/git/nitro-v3/src/build/rolldown/config.ts:77`; `$SRC/git/nitro-v3/src/build/rollup/config.ts:75`; `$SRC/git/nitro-v3/src/config/defaults.ts:79`.

Sentry relevance: Frames inside bundled dependencies (including bundled `@sentry/*` and OTel code) cannot be source-mapped unless the user sets `experimental.sourcemapMinify: false`. The `_libs/*.mjs.map` files still exist, with empty mappings, so an upload step finds a map file for each chunk.

### F12. The `sources` of bundled dependency code point to the dependency's published file, not its original source (unverified for Rolldown)

Nitro v3 has no plugin that reads a dependency's `//# sourceMappingURL` input map at build time. Vite 8 reads input maps from files only in its dev transform path (`extractSourcemapFromFile` in `loadAndTransform` and the module runner). I did not find whether Rolldown or Rollup chain input maps of `node_modules` files by themselves. I believe they do not, but a probe must confirm it.

Evidence: no hit for `sourceMappingURL` in `$SRC/git/nitro-v3/src/build/` (only in `src/runtime/internal/error/_sourcemap.ts:79`, a runtime error helper); Vite dev path at `$SRC/npm/vite_8.4.4/package/dist/node/chunks/node.js:19320-19340` and `:34228-34235`.

Sentry relevance: Even with `sourcemapMinify: false`, a frame in bundled `@sentry/node` maps to `node_modules/@sentry/node/build/esm/...js`, not to the TypeScript source. Ticket 14 should check this.

### F13. Traced packages in `node_modules` do not get their `.map` files

`@vercel/nft` follows code and asset references. It has no handling for `sourceMappingURL` comments or `.map` files. nf3 copies only the files that nft reports, except for full-trace packages (`pkg*` or `FullTracePackages`). Traced JS files can keep a `//# sourceMappingURL=` comment that points to a file that is not in the output. Not confirmed with a build.

Evidence: no `sourceMappingURL` handling in `$SRC/npm/_vercel_nft/package/out/` (the only `.map`-like hit is a hard-coded asset in `utils/special-cases.js:311`); `fullTraceInclude` docs at `$SRC/npm/nf3_0.4.4/package/dist/_chunks/types.d.mts:91-108`.

Sentry relevance: For externalized dependencies (all of them on v2, a few on v3), stack frames point to real files in `.output/server/node_modules`. Their maps are absent unless the user full-traces the package. An upload step that scans `.output/server` finds those JS files but not their maps.

## Findings: Nitro v2 deltas

### F14. v2 externalizes and traces every importable `node_modules` package

The `node-externals` plugin returns `null` (bundle) for ids in `inline`. For all other ids it resolves the file. If `isValidNodeImport` fails, it bundles the file. If trace is off, it externalizes the absolute path. In trace mode it externalizes any id that has a `node_modules` package name, and it bundles ids without a package name (app code). Default `inline` entries: `#`, `~`, `@/`, `~~`, `@@/`, `virtual:`, `nitro/runtime`, `nitropack/runtime`, the entry dir, `runtimeDir`, `srcDir`, string handlers, `.wasm` (if enabled), and in production the Nitro runtime dependencies (`h3`, `defu`, `unstorage`, `ofetch`, `crossws`, ... 23 names). `externals.traceInclude` adds packages to trace by name. `experimental.legacyExternals` selects an older plugin.

Evidence: `$SRC/git/nitro-v2/src/rollup/config.ts:413-505`; `$SRC/git/nitro-v2/src/rollup/plugins/externals.ts:88-103`, `:105-244`; `$SRC/git/nitro-v2/runtime-meta.mjs:9-33`; options type `$SRC/git/nitro-v2/src/types/rollup.ts:39-59`.

Sentry relevance: On v2, `@sentry/node`, OTel and the libraries they patch load from `.output/server/node_modules`, so OTel runtime hooks work. A build-time orchestrion transform sees no dependency code unless the SDK adds the libraries to `externals.inline`. The Sentry Nuxt module does this (`$REPO/packages/nuxt/src/vite/orchestrion.ts:69-75`).

### F15. v2 trace output layout

`buildEnd` runs `nodeFileTrace` directly (no nf3) with `base: "/"`, `processCwd: rootDir`, `exportsOnly: true`. It writes files to `<outDir>/node_modules/<pkg>`. If several versions are traced, it writes each to `node_modules/.nitro/<name>@<version>` and links them. It writes `<outDir>/package.json`. `nitro-dev` and `nitro-prerender` set `externals: { trace: false }`. `base-worker` sets `node: false`, `noExternals: true`, which installs a `no-externals` plugin that throws on any id it cannot bundle.

Evidence: `$SRC/git/nitro-v2/src/rollup/plugins/externals.ts:245-265`, `:367-401`, `:485-510`; `$SRC/git/nitro-v2/src/presets/_nitro/nitro-dev.ts:11`; `$SRC/git/nitro-v2/src/presets/_nitro/nitro-prerender.ts:11`; `$SRC/git/nitro-v2/src/presets/_nitro/base-worker.ts:6-8`; `$SRC/git/nitro-v2/src/rollup/config.ts:414-454`.

Sentry relevance: Same layout idea as v3 (`.nitro/` instead of `.nf3/`), but with many more packages. Debug ID injection or upload that walks `.output/server` sees a large `node_modules` tree on v2.

### F16. v2 source map defaults differ from v3

v2 defaults `sourceMap: true`. Rollup output sets `sourcemapExcludeSources: true` and `sourcemapIgnoreList` for `node_modules`. `nitro:sourcemap-minify` only empties `mappings` of maps whose sources are all `node_modules`. It does not delete `sourcesContent` (already excluded) or `x_google_ignoreList`. Because most dependencies are external on v2, few `node_modules`-only chunks exist.

Evidence: `$SRC/git/nitro-v2/src/core/config/defaults.ts:86`; `$SRC/git/nitro-v2/src/rollup/config.ts:149-153`, `:556-562`; `$SRC/git/nitro-v2/src/rollup/plugins/sourcemap-min.ts:18-27`.

Sentry relevance: On v2, bundled dependency code is rare. The `x_google_ignoreList` field survives, so tools that read it can mark library frames.

## Findings: host defaults (brief)

### F17. Nuxt 4 (nitropack 2) and Nuxt 5 (nitro 3) change the inline lists

Nuxt 4.7.1 sets `externals.inline` to `vue`/`@vue/` (unless `experimental.externalVue`), `@nuxt/`, `buildDir`, `build.transpile` entries, Nuxt dist ids and layer `app.config` files. All other packages follow F14. Nuxt 5.0.0-alpha.0 maps the same idea to `noExternals` (plus `nuxt/dist`, `NON_JS_FILE_RE`) and uses `traceDeps` for the Vue server renderer when `vue.runtimeCompiler` is on. All other packages follow F2.

Evidence: `$SRC/npm/_nuxt_nitro-server_4.7.1/package/dist/index.mjs:1806-1823`; `$SRC/npm/_nuxt_nitro-server_5.0.0-alpha.0/package/dist/index.mjs:3092-3108`; peer `nitro ^3.0.261211-rc` at `$SRC/npm/_nuxt_nitro-server_5.0.0-alpha.0/package/package.json:100`.

Sentry relevance: The same Sentry Nuxt module sees "most deps external" on Nuxt 4 and "most deps bundled" on Nuxt 5. Its externals logic must branch on the Nitro major. It already branches in `orchestrion.ts` and `utils.ts`.

## What this means for instrumentation

This summary combines F2, F7, F9, F10 and F14. The behavior of OTel and orchestrion is from their design and the Sentry source, not from a probe.

| Build | Library (`pg`, `express`, ...) | OTel (`require-in-the-middle` / `import-in-the-middle`) | Build-time orchestrion transform | Runtime orchestrion hook |
| --- | --- | --- | --- | --- |
| v3 `node-server` / `vercel`, default | bundled | cannot patch | can patch (runs on the bundled source) | cannot patch |
| v3, library in `traceDeps` | external, traced | can patch | cannot patch | can patch |
| v3 dev / prerender | external, not traced | can patch | no bundle (Sentry Nuxt skips dev) | can patch |
| v3 / v2 `cloudflare-module` | bundled | not applicable | can patch | not applicable |
| v2 `node-server` / `vercel`, default | external, traced | can patch | cannot patch unless in `externals.inline` | can patch |

A library that publishes to `diagnostics_channel` by itself works in all rows, because channel names are process-global.

Evidence for the Sentry side: `$REPO/packages/nuxt/src/vite/orchestrion.ts:63-75` (adds the rollup transform, inlines `INSTRUMENTED_MODULE_NAMES` on v2); `$REPO/packages/server-utils/src/orchestrion/instrumentation.ts` (subscribes when a bundler transform or the runtime hook marks a module as injected).

Sentry relevance: The bundle-vs-external decision picks the instrumentation method. On Nitro v3 the default favors build-time transforms. On Nitro v2 the default favors runtime hooks.

## Unverified

- F7: two copies of `@sentry/node` when an external Sentry package and app code both import it. Inferred from code.
- F12: whether Rolldown or Rollup read input source maps of `node_modules` files.
- F13: dangling `sourceMappingURL` comments in traced files, and no `.map` files in `.output/server/node_modules`.
- The instrumentation table describes design behavior. No probe ran.

## Open questions / for other tickets

- Ticket 04 / 14: confirm F11 in a probe. Do `_libs/*.mjs.map` files have `"mappings": ""`, and what do mixed chunks (`inlineDynamicImports` presets) contain?
- Ticket 07: does `sentry-cli sourcemaps inject` on `.output/server` also walk `node_modules`, and do the traced files with dangling `sourceMappingURL` comments cause warnings or wrong debug IDs?
- Ticket 12 / 13: count the packages in `.output/server/node_modules` for a standalone v3 app with `@sentry/node`, and for `@sentry/tanstackstart-react` (F7 duplicate risk).
- Ticket 17 (SDK audit): which Sentry SDKs on Nitro v3 rely on OTel runtime hooks for libraries that are now bundled (for example SolidStart 2 and TanStack Start on Nitro v3)? Does any SDK add libraries to `traceDeps`?
- Map "Not yet specified", monorepo layouts: under pnpm, nf3 resolves force-traced names from `traceIncludeRoots` (F6). This may change which version gets hoisted at `node_modules/<name>`.
- nf3 `NonBundleablePackages` keeps `@sentry/tanstackstart-react` only because of a Vite plugin export (nf3 issue #20). If the SDK moved the Vite plugin to a subpath, the entry may be stale.
