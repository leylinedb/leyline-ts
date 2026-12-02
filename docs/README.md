# TypeScript SDK Documentation

This directory holds handwritten TypeScript guides and examples owned by `leylinedb/leyline-ts`.
Generated source files under `src/` and `AGENTS.md` are synced automatically from the Leyline API contract; edit files in `README.md`, `docs/`, `examples/`, and `tests/` directly in this repository.

## Topics

- **Authentication:** Pass a static API key string or an async `token: () => Promise<string>` callback to `new LeylineClient({ token })`.
- **Retries & Idempotency:** Transient `429`, `5xx`, and retryable `409 ConflictException` reasons (`concurrentModification`, `writeOutcomeUnknown`) retry automatically with bounded jittered backoff while honoring `Retry-After` and preserving `clientToken`. Permanent `409` reasons fail on the first attempt.
- **Serialization:** Use `stringifyJson(value)` whenever serializing responses or query results that may contain `bigint`.
- **API Reference:** See [leylinedb.com/docs/api/](https://leylinedb.com/docs/api/) for every operation, error shape, and role permission.
