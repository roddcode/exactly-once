# Changelog

## 0.3.2 - 2026-12-10

### Fixed

- `fromPg` rejects a `ROLLBACK` command tag returned by `COMMIT`, reports SQLSTATE `40003` as ambiguous, and discards clients after a failed rollback.
- JSON validation rejects array accessors, inherited indices and custom array prototypes without evaluating accessors. Commit receipt construction uses the validated serialized result.

### Documentation

- Clarify stable host-owned idempotency keys, revival, retention, transaction ownership and the PostgreSQL-local guarantee.

## 0.3.1 — 2026-11-13

### Changed

- MCP tool descriptions now state the actual guarantee: at most one committed PostgreSQL effect per action, with receipt replay. `propose_action` no longer advertises unconditional idempotency; rejected or expired proposals can be revalidated.
- `validate` now receives a deep-frozen snapshot of the persisted payload. Callbacks that mutated the payload are affected: strict mode throws and sloppy mode ignores the mutation, so they can no longer validate values that `apply` will not commit.

### Fixed

- `validate` can no longer approve a value that differs from the persisted payload.

### Added

- `examples/mcp-retry`: a runnable MCP client and server that commit twice over separate connections and verify one domain row, one committed action, and one persisted receipt.

## 0.3.0 — 2026-11-13

### Breaking

- Require Node 22.13+ (Node 20 is EOL) and PostgreSQL 15+; CI covers Node 22/24 and PostgreSQL 15/16/17/18.
- Enforce JSON-compatible payloads and `apply` results. Unsupported values now fail with `E_INVALID_PAYLOAD` or `E_INVALID_RESULT`; a void result is stored as `null`.
- Bind idempotency identity to `(scope, key, actionType, payload)` in every state, including `committed`.
- Scope `commit(actionId)` to the authority's scope; cross-scope ids return `E_NOT_FOUND`.
- Start hold TTL after `validate` approves and use PostgreSQL `clock_timestamp()` for expiry decisions.
- Persist `expired` and its event before `E_HOLD_EXPIRED`; `get` reports effective expiry without writing.
- Require the MCP adapter peers `@modelcontextprotocol/sdk` 1.32+ and Zod 4.6.6+ when using `exactly-once/mcp`.

### Fixed

- `ActionRejected` and `validate` deny no longer leave domain writes committed.
- Commits and revivals no longer execute a different action type or payload than the one identified by the key.
- Revivals and commits are serialized without duplicate `expired`/`committed` events.
- `fromPg` survives client connection errors, discards broken clients, and exposes `PgCommitUnknownError` for ambiguous `COMMIT` outcomes.
- Added quickstart, scope-isolation, expiry, adapter-resilience and same-action commit-storm regressions.

### Packaging

- Publish `docs/` and this changelog in the npm tarball.
- Add the MCP stdio smoke test to CI.
- The MCP server announces version `0.3.0`.
