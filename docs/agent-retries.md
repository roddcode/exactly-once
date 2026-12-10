# How to make AI agent tool calls idempotent in PostgreSQL

An agent can retry a tool after a timeout, connection loss, worker restart or replay. The absence of a successful response is not proof that the database rolled back. A retry must identify the same logical command, and the database must enforce its business invariants.

[exactly-once](https://github.com/roddcode/exactly-once) is an MIT-licensed TypeScript library for this transaction boundary, not an exactly-once delivery service. It records an action's identity, validates a proposal, commits its PostgreSQL effect and persists a receipt in the same transaction.

## Choose the right mechanism

| Failure mode | Mechanism |
| --- | --- |
| The same message redelivers the same booking command | Stable idempotency key, scoped to the tenant and bound to the action and payload |
| Two workers commit the same held action simultaneously | Row lock and a persisted receipt |
| Two different booking commands target the same slot | Domain-level conditional SQL, uniqueness constraint or lock |
| The database commits but the response is lost | Reconcile using the same action ID or original key and payload |
| An HTTP payment request succeeds but the connection closes | Provider-side idempotency, or a durable outbox and reconciliation |
| The model attempts an operation without permission | Host authentication and authorization |

These mechanisms are complementary. Deduplication alone cannot prevent two *different* commands from booking the same slot.

## Make the key stable

Bind the key in the trusted application to the logical operation. A generated tool-call ID may change on retries, so it is generally not an appropriate identity unless your host guarantees its stability. Bind the key to the tenant, operation type and exact payload; don't let a model choose a new identity to bypass a previous outcome.

```ts
const proposal = await authority.propose("createBooking", { slot: "sat-1500" }, {
  idempotencyKey: originalCommandId,
});

if (proposal.status === "approved") {
  const result = await authority.commit(proposal.actionId);
  // Interpret the returned status; do not infer success from the proposal.
}
```

The complete [booking example](../README.md#quickstart) shows how to define the authority and enforce the domain rule within the same PostgreSQL transaction.

## Why a PostgreSQL COMMIT can return ROLLBACK

A SQL error can abort a transaction even when application code catches the exception. PostgreSQL can then answer a subsequent COMMIT with a ROLLBACK command tag.

Reproduce this in an isolated development database:

```sql
BEGIN;
CREATE TEMP TABLE retry_demo (id integer);
INSERT INTO retry_demo VALUES (1);
SELECT 1 / 0;
COMMIT;
-- ROLLBACK
```

No successful effect should be reported in this case. In version 0.3.2, the `fromPg` adapter checks the command tag and rejects false successful transactions. It distinguishes this known rollback from ambiguous commit failures, including SQLSTATE `40003` (statement completion unknown).

For unknown commit outcomes, retry using the same action identity. Do not generate a fresh key to "start over." See the [error reference](errors.md#pgcommitunknownerror) for details.

## Verify it yourself

The [PostgreSQL resilience tests](https://github.com/roddcode/exactly-once/blob/v0.3.2/test/integration/pg-resilience.test.ts) exercise swallowed SQL errors, terminated connections and simulated lost commit responses. The [concurrency suite](https://github.com/roddcode/exactly-once/tree/v0.3.2/test/concurrency) covers multiple commits to one action and competing actions.

The [MCP retry example](https://github.com/roddcode/exactly-once/tree/v0.3.2/examples/mcp-retry) runs without an LLM or provider API key; it needs PostgreSQL, Node.js and the package dependencies.

```bash
pnpm install --frozen-lockfile
pnpm db:up
pnpm build
pnpm example:mcp-retry
```

It checks that two commit attempts over separate connections return the same receipt and leave one domain row, one committed action and one committed event. The [CI matrix](https://github.com/roddcode/exactly-once/actions/workflows/ci.yml) tests the package on PostgreSQL 15–18 and Node 22/24.

## Boundaries

A hold is not an inventory reservation, and a receipt does not guarantee an external HTTP operation. The host owns authorization; the domain callback owns validation and atomic writes. Keep committed identities for as long as retries are possible. See [Architecture](architecture.md), [MCP security](mcp.md#security-and-operations), and [reactive-fsm](https://github.com/roddcode/reactive-fsm) for a separate state-based tool-gating layer.
