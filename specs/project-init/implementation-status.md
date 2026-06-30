# project-init — Implementation Status

Generated: 2026-06-30. Spec: `specs/project-init/`. 1 of 4 tasks complete.

```mermaid
flowchart TB
    SPEC["Spec: project-init<br/>Rust booking-engine baseline"]

    %% ===== TASK 001 — DONE =====
    subgraph T1["Task 001 — Cargo crate + toolchain/fmt/lint gates ✅ IMPLEMENTED"]
        direction TB
        A1["cargo init binary crate"]:::done
        A2["rust-toolchain.toml (edition 2024 pin)"]:::done
        A3["rustfmt.toml"]:::done
        A4["clippy.toml + [lints] deny-warnings"]:::done
        A5[".gitignore (/target, .env)"]:::done
        A6["fmt --check / clippy -D warnings green"]:::done
    end

    %% ===== TASK 002 — TODO =====
    subgraph T2["Task 002 — Axum boot + config/tracing + module skeleton ⬜ BLOCKED"]
        direction TB
        B1["src/lib.rs + domain|api|db modules"]:::todo
        B2["src/config.rs (port from env, fail-fast)"]:::todo
        B3["src/error.rs (thiserror + anyhow)"]:::todo
        B4["Axum router boots on configured port"]:::todo
        B5["tracing-subscriber init once"]:::todo
        B6["GET /health -> 200 + handler test"]:::todo
    end

    %% ===== TASK 003 — TODO =====
    subgraph T3["Task 003 — sqlx PgPool + secrets + migrations ⬜ BLOCKED"]
        direction TB
        C1["add sqlx (postgres, macros, migrate)"]:::todo
        C2["src/state.rs AppState holds PgPool"]:::todo
        C3["DATABASE_URL fail-fast, no secret logged"]:::todo
        C4[".env.example committed / .env ignored"]:::todo
        C5["migrations/ tracked + empty"]:::todo
    end

    %% ===== TASK 004 — TODO =====
    subgraph T4["Task 004 — commit hygiene + smoke test + docs ⬜ BLOCKED (hitl)"]
        direction TB
        D1[".pre-commit-config.yaml (fmt+clippy)"]:::todo
        D2["cliff.toml (git-cliff changelog)"]:::todo
        D3["tests/smoke.rs (/health 200 e2e)"]:::todo
        D4["README + cargo doc"]:::todo
        D5["full step-11 gate green"]:::todo
        D6["await human-approved initial commit"]:::todo
    end

    SPEC --> T1 --> T2 --> T3 --> T4

    classDef done fill:#1b5e20,stroke:#0d3311,color:#ffffff;
    classDef todo fill:#4a3b00,stroke:#2a2200,color:#ffd54f;
    style T1 fill:#0d3311,stroke:#2e7d32,color:#ffffff
    style T2 fill:#1c1c1c,stroke:#777,color:#ddd
    style T3 fill:#1c1c1c,stroke:#777,color:#ddd
    style T4 fill:#1c1c1c,stroke:#777,color:#ddd
```

## State summary

| Task | Status | Reality |
|---|---|---|
| 001 toolchain/fmt/lint | ✅ implemented | All 6 files present, committed (`0faeabe`) |
| 002 Axum boot/config/modules | ⬜ blocked by 001 | none of `lib.rs/config.rs/error.rs/api/domain/db` exist; `main.rs` still 3-line stub |
| 003 sqlx pool/secrets/migrations | ⬜ blocked by 002 | no `state.rs`, `.env.example`, `migrations/` |
| 004 hygiene/smoke/docs | ⬜ blocked by 003 (hitl) | no `pre-commit`, `cliff.toml`, `tests/`, `README` |

Green = done, amber = to-do. Chain strictly sequential (`blocked_by`).
