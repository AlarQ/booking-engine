---
id: 002
name: Boot Axum router on configured port with tracing, 3-tier errors, and src/domain|api|db module skeleton
status: blocked
max_files: 9
interaction: afk
implementer: generalist
blocked_by: [001]
estimated_files:
  - Cargo.toml
  - src/main.rs
  - src/lib.rs
  - src/config.rs
  - src/error.rs
  - src/api/mod.rs
  - src/api/health.rs
  - src/domain/mod.rs
  - src/db/mod.rs
ground_rules:
  - languages/rust/api-layer.md
  - languages/rust/error-handling.md
  - languages/rust/observability.md
  - security/deps-and-config.md
  - architecture/general.md
  - languages/rust/anti-patterns.md
test_cases:
  - GET /health returns 200 against the running server
  - server binds the configured default port and logs startup via tracing
  - invalid/unparseable config value fails fast at startup with non-zero exit
technical_acceptance:
  - "cargo build succeeds; cargo run boots the Axum router and binds the configured port"
  - "cargo fmt --all -- --check and cargo clippy --all-targets --all-features -- -D warnings both exit 0"
  - "cargo test green (health handler test passes)"
  - "tracing-subscriber initialized exactly once at startup; logs emit at startup"
  - "src/domain, src/api, src/db modules resolve; layout matches PRD single-crate module layout"
  - "Axum/tower-http/tokio versions verified via Context7, not hardcoded from memory"
---

## Objective
Stand up a runnable Axum app (tokio) that loads port from env/config, initializes tracing, exposes a trivial health route, and establishes the `domain`/`api`/`db` module layout with thiserror/anyhow error scaffolding — the first end-to-end "server runs" tracer bullet.

## Acceptance
| # | Given | When | Then |
|---|-------|------|------|
| 1 | no `PORT`/config override | binary starts | binds Axum to the documented default port; logs startup via `tracing` |
| 2 | running server | `GET /health` request handled | returns `200` |
| 3 | invalid/unparseable config value | binary starts | fails fast, non-zero exit, clear non-leaking error |
| 4 | Context7 consulted first | deps added | `Cargo.toml` pins resolved Axum/tower-http/tokio versions (no guessed versions) |

## Approach
- Consult Context7 for current Axum/tower-http/tokio setup before adding deps; pin resolved versions.
- `src/config.rs`: typed config load (port), fail-fast on invalid value.
- `src/error.rs`: lib-level `thiserror` error type; `anyhow` at the binary boundary.
- `src/api/mod.rs` router builder + `src/api/health.rs` handler with a unit test.
- `src/domain/mod.rs` and `src/db/mod.rs` are placeholder modules only — no domain types, no DB logic (DB wiring is task 003).

## Implementation Log
