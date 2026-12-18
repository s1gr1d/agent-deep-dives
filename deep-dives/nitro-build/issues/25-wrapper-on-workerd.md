# Does a dynamic entry wrapper work on cloudflare-module?

Type: research
Mode: AFK
Status: resolved
Blocked by: None
Skills: research, unslop

## Question

Research 21 shows that only `--import` or a dynamic entry wrapper runs init before all dependency code, and `--import` does not exist on workerd. Does a wrapper entry with top-level `await import()` work in the `cloudflare-module` output (local `wrangler dev`, no deploy)? Does it work with the module worker `fetch` export shape, and how does it change the cold start? Use a copy of a v3 `cloudflare-module` probe.

## Answer

Yes. The dynamic wrapper (`import "<init>"; const mod = await import("<entry>")`) starts in local workerd (wrangler 4.170.0) in CLI mode and plugin mode, also with `minify`. Init runs before every bundled library, and `fetch`, the scheduled handler and a Durable Object work. I got no error about top-level `await` or `import()`.
Two rules apply. The wrapper must re-export each named Worker export by name (`export const $DurableObject = mod.$DurableObject`). A default-only wrapper drops `$DurableObject`, and the Worker does not start when the binding is declared. The top-level `await` must settle in one microtask drain: a timer or I/O before the `import()` stops startup.
The cold start did not change in a way that I could measure (local, noisy). The app graph still runs in the startup phase.
Findings: [research/25-wrapper-on-workerd.md](../research/25-wrapper-on-workerd.md). Probes: `~/Documents/DEV/nitro-probes/wrapper-workerd/`, `wrapper-workerd-vite8/`.
