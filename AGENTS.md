# AGENTS.md

> **Frozen at `vv-agent-contract` `23.0.0` / `0.21.x` — maintenance only** (security, data integrity, v23 correctness fixes, build upkeep; no new kernel/wire/public features). See `docs/frozen-v23-maintenance.md`.

This file is a short routing map (`CLAUDE.md` symlinks here). Keep durable documentation in `docs/`.

## Documentation Index

- `docs/index.md` — master documentation index; read first for multi-module tasks.
- `docs/frozen-v23-maintenance.md` & `docs/parity-contract.md` — locked `23.0.0` contract rules (`contract.lock.json`) and v23 producer mappings.
- `docs/architecture.md` — runtime, SDK, memory, tools, backend, and workspace boundaries.
- `docs/development.md` & `docs/model-settings.md` — cargo workflows, test selection, `LLM_SETTINGS`, and `vv-llm` integration.
- `crates/vv-agent/examples/README.md` — user-facing Rust SDK examples.

## Repository Rules

- Work from `vv-agent-rs/` root. Never read or commit real key files (`crates/vv-agent/tests/dev_settings.json` is local-only; use `dev_settings.example.json` and never read sibling repo keys).
- Never edit vendored parity fixtures or sync to sibling `vv-agent-contract` `HEAD` (`v45.1.0` is Python-only).
- Never add model aliases or compatibility decoders; versions are strict rejection boundaries. Provider HTTP details belong in `vv-llm`.

## Common Commands

```bash
python3 scripts/contract_snapshot.py check
cargo fmt --check
cargo test -p vv-agent -- --test-threads=1
cargo check --examples
cargo clippy --all-targets --all-features -- -D warnings
# Targeted iteration:
cargo test -p vv-agent --test vv_llm_integration --test runtime_cycle --test public_sdk_redesign
```

## Change Boundaries

- Config & CLI: `crates/vv-agent/src/config/`, `crates/vv-agent/src/cli/`
- LLM bridge, Runtime & SDK: `crates/vv-agent/src/llm/`, `crates/vv-agent/src/runtime/`, `crates/vv-agent/src/sdk/`
- Tools, Memory, Workspace & Skills: `crates/vv-agent/src/{tools,constants,memory,workspace,skills}/`
- Update matching `crates/vv-agent/tests/*.rs` suites when changes cross boundaries.
