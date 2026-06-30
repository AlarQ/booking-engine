---
id: 001
name: Initialize Cargo binary crate with pinned toolchain, rustfmt, and clippy gates
status: done
max_files: 6
interaction: afk
implementer: generalist
blocked_by: []
estimated_files:
  - Cargo.toml
  - rust-toolchain.toml
  - rustfmt.toml
  - clippy.toml
  - src/main.rs
  - .gitignore
ground_rules:
  - languages/rust/_index.md
  - security/deps-and-config.md
  - architecture/general.md
test_cases:
  - cargo fmt --all -- --check exits 0 on the fresh crate
  - cargo clippy --all-targets --all-features -- -D warnings exits 0
  - rust-toolchain.toml pins edition 2024 and build honors it
technical_acceptance:
  - "cargo build succeeds"
  - "cargo fmt --all -- --check exits 0"
  - "cargo clippy --all-targets --all-features -- -D warnings exits 0"
  - "rust-toolchain.toml pins edition 2024; build does not fall back to a different edition"
  - "Cargo.toml contains a [lints] table denying clippy warnings"
  - ".gitignore excludes /target and .env; pre-existing .git directory unchanged"
task_base_sha: 4b825dc642cb6eb9a060e54bf8d69288fbee4904
---

## Objective
`cargo init` a binary crate and pin edition-2024 toolchain + rustfmt + clippy-deny-warnings config so every later slice builds against a reproducible, lint-clean baseline.

## Acceptance
| # | Given | When | Then |
|---|-------|------|------|
| 1 | repo with `.git` but no Cargo crate | `cargo init --bin` runs | `Cargo.toml` + `src/main.rs` exist; existing `.git` untouched (no `git init`) |
| 2 | `rust-toolchain.toml` present | `cargo build` runs | edition 2024 honored; no fallback edition |
| 3 | format gate | `cargo fmt --all -- --check` runs | exits 0 |
| 4 | lint gate | `cargo clippy --all-targets --all-features -- -D warnings` runs | exits 0 |

## Approach
- Run `cargo init --bin` in the existing repo root; do not run `git init` (`.git` already present).
- Add `rust-toolchain.toml` pinning the toolchain + edition 2024; add `rustfmt.toml` and `clippy.toml`.
- Add a `[lints]` table in `Cargo.toml` denying clippy warnings (mirrors the CI gate).
- Confirm `.gitignore` excludes `/target` and `.env`.

## Implementation Log

### 2026-06-30 — generalist, single-branch, technical track

**Interface / config choices**
- `cargo init --bin --vcs none --edition 2024 .` in repo root. Used `--vcs none` so cargo did **not** touch the pre-existing `.git` and did **not** generate its own `.gitignore` — hand-authored `.gitignore` instead (acceptance #1/#6). `.git` confirmed intact.
- `rust-toolchain.toml`: pinned `channel = "1.95.0"` + `components = ["rustfmt", "clippy"]`. `rust-toolchain.toml` has no `edition` key — edition 2024 is declared in `Cargo.toml`; the pinned channel (≥1.85) is what makes edition 2024 buildable. Verified rustc is invoked with `--edition=2024` (no fallback) and `rustup show` reports the toolchain is overridden by this file.
- `rustfmt.toml`: `edition = "2024"` so formatting matches the compile edition.
- `clippy.toml`: `msrv = "1.95.0"` so clippy gates suggestions to the pinned compiler.
- `Cargo.toml` `[lints.clippy] all = { level = "deny", priority = -1 }` — denies clippy warnings at crate level (mirrors the `-D warnings` CI gate); `priority = -1` leaves room for narrower overrides later.

**Verification (all green)**
- `cargo build` → exit 0; `cargo fmt --all -- --check` → exit 0; `cargo clippy --all-targets --all-features -- -D warnings` → exit 0.

**Deviations**
- `max_files: 6` — actual new files = 7 (the 6 `estimated_files` + the auto-generated `Cargo.lock`). `Cargo.lock` is a generated lockfile (pin-deps ground rule), not hand-authored, so it was not in `estimated_files`; well under the `small`-tier 10-file ceiling.
- Repo had **zero commits** and **no remote** at task start. `feat/project-init` created from the unborn `main` (branch switch); `task_base_sha` recorded as the empty-tree sha `4b825dc…` so `/validate` diffs the full initial tree. Durability push skipped — no `origin` remote configured.

**Refactors:** none — minimal scaffold, nothing to deepen.
