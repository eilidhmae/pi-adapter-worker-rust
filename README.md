# pi-adapter-worker-rust

> **Skeleton — v2 release.** The directory structure mirrors the
> canonical `pi-adapter-template`. `training/scripts/build-dataset.py`
> still contains the template stub — it must be replaced with a Rust
> corpus walker before the first release.

LoRA adapter for `mlx-community/Qwen3-Coder-7B-Instruct-4bit` specialized
for **idiomatic Rust**: ownership/lifetimes, `Result`/`?` error
propagation, async/Tokio patterns, `cargo` conventions. Composes with
the worker and manager roles in
[pi-tools](https://github.com/eilidhmae/pi-tools).

The orchestrator does not use this adapter.

## v1 status

Skeleton only. Defer until v1 of `worker-go` and `adversary-general`
have shipped and the recipe has proven.

## What needs filling in for v1

- `training/scripts/build-dataset.py` — Rust corpus walker (parse `.rs`
  files via `syn`-style regex or shell out to `rust-analyzer`; pair
  function bodies with `#[test]` blocks).
- `training/prompt-template.md` — Rust idioms, ownership/lifetimes,
  error handling, async conventions.
- `eval/golden/*.json` — Rust-specific format-compliance prompts.
- `training/scripts/eval.py` — `format_compliance` should run `cargo
  check` (or at least `rustfmt --check`) on extracted code.
- `DATASHEET.md` — concrete corpus sources (rustlings? curated
  Apache-2.0/MIT crates), filtering, expected eval targets.

Everything else inherits from `pi-adapter-template`.

## Use with pi (after v1 ships)

```bash
pi --provider local-mlx --model qwen3-coder-7b+rust "..."
```

Adapter id: `qwen3-coder-7b+rust`. See
[pi-tools/MODELS.md](https://github.com/eilidhmae/pi-tools/blob/main/MODELS.md)
for installation.

## License

MIT. See [`LICENSE`](LICENSE).
