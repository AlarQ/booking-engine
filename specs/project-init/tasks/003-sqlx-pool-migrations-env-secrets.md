---
id: 003
name: Wire sqlx PgPool into AppState with fail-fast DATABASE_URL and empty migrations dir
status: blocked
max_files: 9
interaction: afk
implementer: generalist
blocked_by: [002]
estimated_files:
  - Cargo.toml
  - src/db/mod.rs
  - src/state.rs
  - src/config.rs
  - src/main.rs
  - src/api/mod.rs
  - .env.example
  - .env
  - migrations/.gitkeep
ground_rules:
  - languages/rust/infrastructure.md
  - security/secrets.md
  - security/deps-and-config.md
  - architecture/general.md
  - languages/rust/error-handling.md
test_cases:
  - PgPool created and stored in AppState when DATABASE_URL is set; server boots
  - missing DATABASE_URL fails fast at startup without printing any credential
  - .env is gitignored and .env.example is committed (no secret tracked)
technical_acceptance:
  - "cargo build succeeds; cargo clippy --all-targets --all-features -- -D warnings exits 0"
  - "with DATABASE_URL set, cargo run boots and holds a live PgPool in AppState"
  - "with DATABASE_URL unset/empty, startup exits non-zero and logs no secret value"
  - "DATABASE_URL read from env only; not present in any tracked file except .env.example placeholder"
  - "migrations/ is tracked and empty (no .sql table definitions)"
  - "cargo test remains green"
---

## Objective
Add sqlx (postgres, macros, migrate) + sqlx-cli usage, construct a `PgPool` from `DATABASE_URL` injected into `AppState`, and scaffold `migrations/` (no tables — schema deferred per PRD) so domain features later have a DB seam.

## Acceptance
| # | Given | When | Then |
|---|-------|------|------|
| 1 | `DATABASE_URL` set | binary starts | `PgPool` created, stored in `AppState`; server boots |
| 2 | `DATABASE_URL` absent | binary starts | fails fast, non-zero exit, error prints no credential |
| 3 | contributor clones repo | inspects tracked files | `.env.example` present; `.env` gitignored (no secret committed) |
| 4 | Context7 consulted | sqlx added | resolved sqlx version + feature flags pinned in `Cargo.toml` |
| 5 | `migrations/` exists | `cargo build` / migration tooling runs | succeeds with zero migrations (no invented tables) |

## Approach
- Consult Context7 for current sqlx setup; pin resolved version + features (`postgres,macros,migrate,runtime-tokio`).
- `src/db/mod.rs`: `PgPool` builder from `DATABASE_URL`.
- `src/state.rs`: `AppState { pool }`, injected into the router via `.with_state(...)`.
- `src/config.rs`: add `DATABASE_URL` read from env only; fail-fast if absent; never log the value.
- Commit `.env.example` placeholder; keep `.env` gitignored. `migrations/.gitkeep` only — schema deferred per PRD.

## Implementation Log
