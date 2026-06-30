# PRD — Project Initialization (Rust stack)

> Track: technical (scaffolding). Migrates a former NestJS/Node init plan to a Rust-focused stack.
> Domain: multi-tenant booking/reservation system (see `.miro/specs/documents/`).

## Problem & value

The repo needs a reproducible, production-grade Rust project skeleton so feature
work (resources, calendars, reservations, RBAC, prepayment) starts on solid,
type-safe, testable foundations. Beneficiary: the dev team — shortest path to a
buildable, lint-clean, test-green baseline with commit hygiene enforced.

## Stack decisions

| Concern | Choice | Rationale |
|---|---|---|
| Git | already initialized | `.git` present; no `git init` |
| Web framework | **Axum** + `tower-http` | tokio-native, tower middleware, best ecosystem fit for modular multi-tenant APIs |
| Async runtime | **tokio** | default for Axum/sqlx |
| DB + migrations | **PostgreSQL** via **sqlx** | compile-time checked SQL, built-in migrations; Postgres range types fit calendar/booking, RLS fits multi-tenant |
| Layout | **single crate** | modules `src/domain` `src/api` `src/db`; refactor to workspace later if boundaries demand |
| Format | **rustfmt** (`rustfmt.toml`) | gate: `cargo fmt --all -- --check` |
| Lint | **clippy** `-D warnings` | gate: `cargo clippy --all-targets --all-features -- -D warnings` |
| Input validation | **skipped** | hand-roll at boundaries for now; no dedicated crate |
| Commit hooks | **pre-commit** + **git-cliff** | language-agnostic hooks (fmt --check, clippy) + changelog; Conventional Commits |
| Tests | **cargo test** | gate: `cargo test --workspace` (no extra tooling) |
| Docs | README + `cargo doc` | |

### Default choices (no fork; revisit on objection)
- Edition **2024**, pinned via `rust-toolchain.toml`
- Errors: `thiserror` (library) + `anyhow` (binary)
- Logging: `tracing` + `tracing-subscriber`
- Config/env: `dotenvy` + `config`/`figment`; secrets via env only (`DATABASE_URL`)

## Initialization order

1. Git — done (already a repo)
2. `cargo init` — binary crate
3. `rust-toolchain.toml` + edition 2024 pin
4. `rustfmt.toml`
5. `clippy.toml` + `[lints]` in `Cargo.toml`
6. Add Axum + tokio + tower-http
7. Add sqlx (postgres, macros, migrate) + sqlx-cli; `.env` `DATABASE_URL`; `migrations/`
8. `.pre-commit-config.yaml` (fmt --check + clippy) + `cliff.toml` (git-cliff) + Conventional Commits
9. `tests/` smoke test
10. README + project documentation
11. Run `cargo fmt --check` && `cargo clippy --all-targets -- -D warnings` && `cargo test`
12. Initial Conventional Commit — **only after explicit approval**

## Constraints / guardrails

- **Command approval**: summarize exact commands before running; no destructive commands; do not remove existing files without approval.
- **Package manager**: Cargo only — do not introduce npm/pnpm/yarn/bun into the Rust repo (pre-commit is Python-based; git-cliff is a standalone binary).
- **No auto-commit**: initial commit only on explicit request.
- **Docs-first**: verify current Axum/sqlx setup via Context7 before scaffolding; do not guess versions.

## Applicable ground rules

From `master-brain/general-knowledge-base/rules/`:

- **code-quality**: pure functions, immutability by default, encode invariants in
  the type system, validate at system boundaries, explicit dependencies via
  injection (no globals/singletons), small functions/modules.
- **security-patterns**: never hardcode secrets (env only); never log
  secrets/tokens/PII; parameterized queries (sqlx enforces this); fail fast on
  missing/invalid config at startup; default-deny on authz (RBAC lives in
  `src/domain`).

## Open items for /propose
- Exact Axum/sqlx/tower-http versions (resolve via Context7 at propose time).
- Whether `config` vs `figment` for env loading.
- Initial migration schema scope (likely deferred to first domain feature).
