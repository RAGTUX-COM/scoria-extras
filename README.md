# scoria-extras

Things made for [Scoria](https://github.com/RAGTUX-COM/Scoria) that are not part of the app:
they build on their own, ship in no release, and would only slow the main repository down.

| Directory | What it is |
| --- | --- |
| [`anya_scoria_gen/`](anya_scoria_gen/) | A procedural generator of scoria logos: one `u64` seed in, one SVG out, the same bytes on every machine. Rust, zero dependencies. Its [`SPEC.md`](anya_scoria_gen/SPEC.md) is the authority. |
| [`img/`](img/) | The artwork the extras measure. `anya_v0_base.svg` is Anya's drawing of the mark, the target the generator is fitted to. |

Each extra is self-contained: `cd` into its directory and follow its README.

```sh
cd anya_scoria_gen
cargo test
cargo run --release -- --seed 7 --out rock.svg
```

## Where this came from

`anya_scoria_gen` lived in the Scoria repository at `docs/anya_scoria_gen` until 2026-12-23.
Its history was carried over commit for commit, with the paths rewritten to this layout.

The marks themselves are Anya's. The master copies, and the logo the app and the site use, stay
in Scoria under `docs/img/marks/`.

## License

MIT, see [`LICENSE`](LICENSE).
