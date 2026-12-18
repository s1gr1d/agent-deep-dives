# Does the Vercel runtime change stack traces or init options for Nitro output?

Type: research
Mode: AFK
Status: resolved
Blocked by: 12
Skills: research, unslop

## Question

v3 `vercel` sets `shouldAddSourcemapSupport: true` when `sourcemap` is on. Does the Vercel Node runtime then remap `Error.stack` before the SDK reads it, so that Sentry gets already-mapped frames? Does `NODE_OPTIONS=--import` work on Vercel functions? Read the Vercel runtime and Build Output API docs first. A probe deploy needs the user's OK in that session.

## Added after research wave 2

- Does a dynamic entry wrapper (init, then top-level `await import()` of the server entry) work in a Vercel function? Research 21 shows it is one of two ways to run init before all dependency code.

## Answer

Probed on a real Vercel deploy (6 variants, project `nitro-vercel-remap-probe`, deleted after with `204`). Findings: [research/22-vercel-runtime-remap.md](../research/22-vercel-runtime-remap.md).

- (a) Yes. `shouldAddSourcemapSupport: true` makes the launcher start Node with `--enable-source-maps`. `Error.stack` then has original frames with root-relative paths (`/server/utils/thrower.ts:11:10`). Without the flag, frames are generated (`file:///var/task/_routes/stack.mjs:4:25`), the same as a local plain `node` run. `vercel.functions.shouldAddSourcemapSupport: false` turns it off (build checked only).
- (b) Yes. `NODE_OPTIONS=--import ./init.mjs` (project env or `.vc-config.json` `environment`) runs before the launcher and before every chunk and external. `cwd` is `/var/task`.
- (c) Yes. The dynamic entry wrapper with top-level `await import()` works and runs init before all dependency code.
