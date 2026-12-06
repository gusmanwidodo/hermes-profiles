---
name: laravel-rust
description: Build apps with Laravel for Rust — the official full-stack Rust framework.
version: 1.0.0
license: MIT
metadata:
  hermes:
    tags: [laravel, rust, framework, inertia, web]
---

# Laravel for Rust

**This is a framework, not a porting tool.** `laravel/rust` is a new full-stack
web framework from the Laravel team — "Laravel Rust is a full-stack web
framework for ambitious applications." MIT, branch `0.x`, 2k stars, pushed
2026-12-03.

It does **not** convert Laravel PHP to Rust. It is a separate framework that
brings Laravel's ergonomics to Rust. To move PHP toward Rust, see
`rust-anything` — and note its limit: `bridge` takes no PHP units, so a
Laravel PHP port stops at the front door.

## Read the framework's own docs, never guess

The `laravel-rust` crate **bundles the complete Markdown documentation for the
exact version the app depends on**. The official skill is emphatic about this:

> Always check the relevant guide before using or changing a framework
> API—never guess from Laravel PHP or other Rust frameworks.

Inside a Laravel-Rust project:

```sh
.agents/skills/writing-laravel-rust-apps/scripts/docs-path.sh
# then open <docs>/documentation.md for the table of contents
```

**This matters more than usual here.** The framework is days old at `0.x`, so
anything a model "remembers" about it is almost certainly invented. Names that
look familiar from Laravel PHP may not exist, or may behave differently.

## The seven official skills, vendored

Pulled verbatim from `.agents/skills/` in the repo (37.7 KB total):

| Reference | Covers |
|---|---|
| `references/writing-laravel-rust-apps.md` | code philosophy, file layout, where things live |
| `references/database-and-models.md` | models, relationships, factories, migrations |
| `references/auth-and-authorization.md` | authentication, policies, verification |
| `references/validation-and-input.md` | validation rules, request input |
| `references/queues-and-workflows.md` | queued jobs, workflows, events |
| `references/inertia-frontend.md` | Inertia pages, props, frontend wiring |
| `references/testing-laravel-rust-apps.md` | test patterns and harness |

Load with
`skill_view('laravel-rust', file_path='references/<name>.md')`.

**Prefer the project's own `.agents/skills/` when working inside a real
Laravel-Rust repo** — those travel with the version in use. These copies are
for orientation before a project exists.

## Conventions worth knowing up front

From the official writing skill, these shape every file:

- **Keep a model, its enums, its policy, and its factory in one file**
  (`src/models/post.rs`), ordered model → policy → factory. Rust does not need
  one type per file.
- **High-level operations first, private helpers below** — files read top-down,
  not alphabetically.
- **Comments almost never.** Clear names instead. A rare `//` is for a
  non-obvious *why*, not to narrate what a block does.
- **No `helpers`, `common`, or `utils` modules.** Code stays in its owning
  domain.
- **No repository traits or manager wrappers** without an immediate real need.
  Direct model queries and visible control flow are preferred.
- Check sibling files first and follow established patterns rather than
  introducing a second way to do the same job.

Layout:

```
src/routes/            web.rs, api.rs, channels.rs
src/http/handlers/     resource handlers
src/http/middleware/   reusable middleware
src/models/            model + enums + policy + factory per file
src/actions/           reusable domain actions
src/jobs/              queued jobs
src/workflows/         workflows
src/rules.rs           validation rules reused across handlers
```

## State on this machine

Rust toolchain is installed and verified: `rustc`/`cargo` 1.100.0,
`rust-anything` 3.2.0. `~/.cargo/bin` is **not on the default PATH** for
non-login shells — prefix with `export PATH="$HOME/.cargo/bin:$PATH"`.

**Laravel CLI 0.5.1** is installed at `~/.laravel/bin` (the installer added
itself to `.bashrc`; for non-login shells use
`export PATH="$HOME/.laravel/bin:$PATH"`).

**PHP is NOT installed, so `laravel new` fails:**

```
{"success":false,"error":"`php` isn't installed; install PHP from https://php.new"}
```

The install script does not bundle PHP — it contains zero references to php,
composer, or herd. Ubuntu 26.04 offers `php8.5-cli`, which needs sudo:

```sh
sudo apt install php8.5-cli php8.5-xml php8.5-mbstring php8.5-curl \
                 php8.5-zip php8.5-sqlite3
```

Ask Gusman before assuming it is there. Note `laravel new` takes
`--no-authentication`, not `--no-interaction`.

**No Laravel-Rust project exists here yet.** Until one does, these references
are reading material; the bundled per-version docs only appear once a project
depends on the crate.

## Pitfalls

- Do not transfer Laravel PHP APIs by memory. Check the bundled docs.
- `0.x` means breaking changes between releases are expected.
- This does not migrate megatix. megatix is Laravel 10.47 / PHP 8.1; adopting
  this framework would be a rewrite, not a migration.
- Do not create unsolicited documentation files in a project — the official
  skill says so explicitly.
