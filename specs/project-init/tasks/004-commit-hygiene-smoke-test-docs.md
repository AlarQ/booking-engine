---
id: 004
name: Install pre-commit + git-cliff + Conventional Commits, add tests/ smoke test and README, run full gate
status: blocked
max_files: 5
interaction: hitl
implementer: generalist
blocked_by: [003]
estimated_files:
  - .pre-commit-config.yaml
  - cliff.toml
  - tests/smoke.rs
  - README.md
  - .gitignore
ground_rules:
  - documentation/general.md
  - languages/rust/testing.md
  - testing/structure.md
  - testing/test-quality.md
  - security/deps-and-config.md
test_cases:
  - pre-commit hook rejects an unformatted staged commit (fmt --check fails)
  - smoke test boots the router and asserts GET /health returns 200
  - git-cliff generates a changelog from cliff.toml without error
technical_acceptance:
  - "pre-commit is installed and its hook rejects an unformatted commit (demonstrated)"
  - "cargo fmt --all -- --check exits 0; cargo clippy --all-targets --all-features -- -D warnings exits 0; cargo test --workspace green"
  - "tests/smoke.rs exercises the router end-to-end (health route 200) via an Axum integration-test shape"
  - "git-cliff runs against cliff.toml and produces changelog output without error"
  - "README documents build, run, env (DATABASE_URL), and the gate commands; cargo doc builds without error"
  - "No commit is created by the agent; final state is all gates green, hooks installed, awaiting human-approved Conventional Commit"
---

## Objective
Wire commit-hygiene enforcement (pre-commit running fmt+clippy, git-cliff changelog, Conventional Commits), add the `tests/` integration smoke test, write README/cargo-doc baseline, and run the full step-11 gate so the repo is verifiably ready for the human-approved initial commit (PRD step 12).

## Acceptance
| # | Given | When | Then |
|---|-------|------|------|
| 1 | unformatted change staged | commit attempted | pre-commit hook rejects it (fmt --check fails) before commit completes |
| 2 | clippy warning introduced | hook runs | blocks the commit |
| 3 | `cliff.toml` + Conventional Commits config | `git-cliff` runs | generates a changelog without error |
| 4 | smoke test | `cargo test --workspace` runs | smoke test boots router, asserts `GET /health` → `200`; suite green |
| 5 | full step-11 gate | `cargo fmt --check && cargo clippy --all-targets -- -D warnings && cargo test` runs | all pass; repo reported ready-to-commit |
| 6 | repo ready | initial commit due | NOT made automatically — waits for explicit human approval (PRD step 12) |

## Approach
- `.pre-commit-config.yaml`: local hooks running `cargo fmt --all -- --check` and `cargo clippy --all-targets --all-features -- -D warnings`.
- `cliff.toml`: git-cliff / Conventional Commits changelog config.
- `tests/smoke.rs`: Axum integration-test shape — construct router, assert health route 200.
- `README.md`: setup, gate commands, run, env (`DATABASE_URL`), `cargo doc`.
- Run the full step-11 gate; stop at "ready-to-commit". Do NOT make the initial commit — `hitl`: human authorizes the first Conventional Commit (PRD step 12).

## Implementation Log
