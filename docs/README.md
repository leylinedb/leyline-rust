# Rust SDK Documentation

This directory holds handwritten Rust guides and examples owned by `leylinedb/leyline-rust`.
Generated crate files under `src/` and `AGENTS.md` are synced automatically from the Leyline API contract; edit `README.md`, `docs/`, `examples/`, and `tests/` directly in this repository.

## Topics

- **Runtime & TLS:** Uses Tokio and `rustls` (ring) with zero C toolchain requirement.
- **Three-state optional fields:** Use `Field::Absent` / `Field::Null` / `Field::Value`, or the generated `.clear_<field>()` builder helpers on clearable update inputs.
- **Retries & Errors:** Transient `429`, `5xx`, and retryable `409 ConflictException` reasons (`concurrentModification`, `writeOutcomeUnknown`) retry automatically while preserving `client_token` and honoring `Retry-After`.
- **API Reference:** See [leylinedb.com/docs/api/](https://leylinedb.com/docs/api/) and [docs.rs/leylinedb](https://docs.rs/leylinedb).
