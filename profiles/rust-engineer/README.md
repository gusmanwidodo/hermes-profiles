# Rust Engineer

Telegram: `@rust_mv_bot`

Two distinct jobs, often confused:

**Build in Rust** — `laravel/rust`, the Laravel team's new full-stack Rust
framework. A framework, not a converter.

**Move to Rust** — `rust-anything`, which profiles a real workload, records the
original's behaviour, and gates every ported unit against that recording.

## Quick start

```bash
hermes --profile rust-engineer chat
```

## Verified toolchain

```
rustc 1.100.0      cargo 1.100.0      rust-anything 3.2.0
doctor: "Everything required is in place" — MCP answered with 22 tools
runtimes: node v24.19.0, python3 3.11.16, cc 15.2.0
```

`~/.cargo/bin` is **not on the default PATH** for non-login shells:

```bash
export PATH="$HOME/.cargo/bin:$PATH"
```

## What can actually be ported here

| Language | Bridge | Status |
|---|---|---|
| TypeScript / JS | napi-rs or wasm | ✅ ready |
| Python | PyO3 | ✅ ready |
| C | C ABI | ✅ `cc` present |
| **PHP** | — | ❌ **`bridge` takes no PHP units** |

So megatix (Laravel 10.47 / PHP 8.1) can be analyzed and front-doored, but not
ported unit by unit. Say that plainly rather than planning around it.

## Skills

| Skill | Role |
|---|---|
| `laravel-rust` | the framework + its 7 official skills vendored under `references/` |
| `rust-anything` | profile → record → port → diff → bench → gate |
| `systematic-debugging` | when a gate fails and the cause is not obvious |
| `automated-verification-loops` | machine-checkable gates |
| `artifact-pyramids` | multi-file output |

## The honest position on this stack

Nothing here is CPU-bound today. `analyze` on OGForge surfaced webhook handlers
and an env parser — not hot loops. The product bottleneck is distribution and
payments.

So this agent's most useful answer is often "measure first, and the measurement
says don't". It profiles before proposing, and reports when a port is not worth
it.
