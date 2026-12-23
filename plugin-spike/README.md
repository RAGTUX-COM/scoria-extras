# plugin-spike

The runtime spike for Scoria's native plugin SDK, run on 2026-11-16: milestone step 2 of the SDK
(commands with a check callback, calling `vault.read`, `vault.modify` and `notice`) built on both
candidate runtimes and measured.

- `wit/plugin.wit`: the spike's WIT world.
- `guest-wit`, `guest-extism`: the same two commands as a Rust guest per route.
- `host-wit`: wasmtime's component model at five compiler tiers, one cargo feature each.
- `host-extism`: extism 1.41, with its defaults and with its minimum.
- `host-baseline`: the same commands in plain Rust, the size every host is measured against.
- `common/spike.rs`: the tempdir vault and the timing code every host includes.

The numbers and what they settled (WIT components over extism, Cranelift with parallel
compilation, wasmtime behind a `plugins` cargo feature) are written up in Scoria's
[`docs/scoria/Plugin SDK.md`](https://github.com/RAGTUX-COM/Scoria/blob/main/docs/scoria/Plugin%20SDK.md),
under "Spike, 2026-11-16". Linux and Windows were measured; macOS was not.

## Running it

Each crate has its own empty `[workspace]` table and lockfile. `run.sh` rebuilds and re-measures
everything with a pinned rustup toolchain whose home sits in `plugin-spike/target`, so nothing
outside the folder changes. On NixOS, from the repository's root:

```sh
nix-shell plugin-spike/shell.nix --run 'plugin-spike/run.sh all'
```

Elsewhere it needs `rustup`, `lld` and `wasm-tools` on the path. The steps are `toolchain`,
`guests`, `builds` (every host variant twice, clean and incremental, so it takes a while) and
`bench`; results land in `plugin-spike/out`. `run-windows.ps1` is the Windows half: see its header.
