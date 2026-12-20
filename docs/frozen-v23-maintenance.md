# Frozen Contract v23.0.0 Maintenance Policy

`vv-agent-rs` is frozen at `vv-agent-contract` `23.0.0` / package series `0.21.x` for maintenance only (security, data integrity, v23 correctness fixes, and dependency/build upkeep). No new kernel, wire, or public behavior is permitted without a new Maker decision.

## Normative Rules

- `contract.lock.json` and generated vendored fixtures remain pinned to `vv-agent-contract` `23.0.0`. Read normative docs at that locked revision; sibling `../vv-agent-contract` `HEAD` targets newer Python-only (`vv-agent` `v45.1.0+`) contracts.
- Never edit vendored fixtures directly or follow automatic latest-contract adoption. `scripts/contract_snapshot.py check` verifies the locked v23 release artifact and its SHA-256 digest, not sibling contract `HEAD`.
- See `docs/parity-contract.md` for v23 producer mappings. Maintenance fixes must preserve v23 public behavior and pass producer tests and full gates.
- Central `support-matrix.json` (schema 2) records Rust as `frozen` with its own version (`23.0.0`), `0.21.x` package series, and verified baseline revision. Later Python adoption does not advance that record.
- Release only `0.21.x` maintenance versions. Reactivating Rust requires a new Maker decision and full adoption of the then-current contract, including producer tests, full gates, and central adoption evidence.
- Keep one v23 public and wire shape. Do not add aliases, migrations, or historical decoders. Schema and protocol versions are strict rejection boundaries: reject missing, stale, unknown, and malformed versions and unknown fields unless the locked v23 contract defines an extension map.
