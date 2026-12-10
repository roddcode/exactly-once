# exactly-once

**PostgreSQL-backed idempotency for AI agent tool calls.**

Agents propose. The database decides.

[![npm version](https://img.shields.io/npm/v/exactly-once.svg)](https://www.npmjs.com/package/exactly-once)
[![CI](https://github.com/roddcode/exactly-once/actions/workflows/ci.yml/badge.svg)](https://github.com/roddcode/exactly-once/actions/workflows/ci.yml)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An open-source TypeScript library for committing an approved AI agent action in PostgreSQL and replaying its persisted receipt on retries, including an optional Model Context Protocol (MCP) server. The guarantee is at most one committed database effect for a stable action identity, not exactly one callback invocation or external HTTP request.

## The problem

AI agents retry. A timeout, a crash, an ambiguous response: every one of them leads to the same move, calling the tool again. When that tool books an appointment or charges a card, the retry can duplicate a real-world action. Application-level checks race the moment two requests arrive together, so the guarantee has to live in the database.

## Why not just an idempotency key?

A stable idempotency key identifies retries of the same action. It does not enforce a business invariant across different actions. For example, two different keys can still compete for the same appointment. exactly-once serializes commits for one identity; your domain must enforce availability with conditional writes, constraints or locks inside `apply`.

## How it works

```
propose → validate against live state → hold → commit (one transaction) → receipt
```

Three verbs: `propose`, `commit`, `get`. Generate the idempotency key in your application from a stable logical operation, not from a fresh model tool-call ID. Reuse that key across timeouts, restarts and retries.

## Quickstart

```bash
npm install exactly-once pg
```

Requires Node 22.13+ and PostgreSQL 15+ (CI covers PostgreSQL 15/16/17/18).

Create the domain table before running the example. The authority only owns its own `cg_*` tables; your domain stays yours.

```sql
create table if not exists slots (id text primary key, booking_id text);
insert into slots (id) values ('sat-1500');
```

```ts
import { Pool } from "pg";
import { ActionRejected, createAuthority, defineAction, fromPg } from "exactly-once";

const createBooking = defineAction<{ slot: string }, { slot: string }>({
  type: "createBooking",
  hold: { ttlSeconds: 300 },
  validate: async (ctx, payload) => {
    const rows = await ctx.tx.query(
      "select 1 from slots where id = $1 and booking_id is null",
      [payload.slot],
    );
    return rows.length > 0
      ? { allow: true }
      : { allow: false, reason: "slot_taken" };
  },
  apply: async (ctx, payload) => {
    // Runs inside the commit transaction. The conditional update is the atomic
    // re-check: if another action took the slot after our hold, zero rows
    // update, and we reject instead of double-booking.
    const updated = await ctx.tx.query(
      "update slots set booking_id = $1 where id = $2 and booking_id is null returning id",
      [ctx.idempotencyKey, payload.slot],
    );
    if (updated.length === 0) {
      throw new ActionRejected("slot_taken");
    }
    return { slot: payload.slot };
  },
});

const authority = createAuthority({
  db: fromPg(new Pool({ connectionString: process.env.DATABASE_URL })),
  actions: [createBooking],
});
await authority.migrate();

const proposal = await authority.propose(
  "createBooking",
  { slot: "sat-1500" },
  { idempotencyKey: "wa-msg-8821" },
);

if (proposal.status === "approved") {
  const result = await authority.commit(proposal.actionId);
  console.log(result);
  // If committed, replaying the commit returns the persisted receipt.
}
```

`validate` is logically read-only and receives a deep-frozen copy of the persisted payload; mutating it cannot change the decision or what `apply` will see. `apply` is the only callback allowed to persist domain writes, and it must re-check the invariant it needs at commit time. A hold is an approved intention, not a reservation.

The guarantee covers PostgreSQL effects. If `apply` calls an external service, give that service a stable idempotency key or publish through an outbox; see [exactly-once, precisely](docs/architecture.md#exactly-once-precisely).

## MCP server

Any MCP-compatible agent can call the protocol as tools. The adapter lives behind the `exactly-once/mcp` subpath, so the core package stays zero-dependency.

```bash
npm install exactly-once pg @modelcontextprotocol/sdk zod
```

```ts
import { Pool } from "pg";
import { createAuthority, defineAction, fromPg } from "exactly-once";
import { connectStdio, createMcpServer } from "exactly-once/mcp";

const authority = createAuthority({
  db: fromPg(new Pool({ connectionString: process.env.DATABASE_URL })),
  actions: [createBooking],
});
await authority.migrate();

const server = createMcpServer({ authority });
await connectStdio(server);
```

Three tools: `propose_action`, `commit_action` and `get_action`. Rejections flow back with reasons and alternatives; operational errors return `isError` with the `E_*` code. Details: [`docs/mcp.md`](docs/mcp.md).

The adapter is not an authorization boundary. Authenticate clients in the host and gate `commit_action` with the approval policy your application requires.

## Retry demonstration

[`examples/mcp-retry`](https://github.com/roddcode/exactly-once/tree/main/examples/mcp-retry) is a runnable MCP client and server. The client proposes an action, commits it, closes the connection, reconnects, and retries the same commit. It then checks PostgreSQL directly: one domain row, one committed action, one receipt.

```bash
pnpm build
pnpm db:up
pnpm example:mcp-retry
```

## Guarantees

- **Exactly-once database effect per identity**: `(scope, key, actionType, payload)` has one committed outcome; replays return the persisted receipt.
- **Domain-checked**: `validate` runs against live state at propose time; `apply` re-checks the domain invariant inside the commit transaction.
- **Same-action concurrency**: a row lock serializes commits for the same action. Different keys on the same resource need conditional SQL, constraints or locks in your domain.
- **Holds with TTL**: expiry is checked after locking the action and before running `apply`; `get` reports effective expiry, and reviving requires the same payload.
- **Audit events**: state changes land in `cg_events`; append-only is an application convention, not database-enforced.
- **PostgreSQL-local**: external effects are outside the transaction. Use provider idempotency keys, an outbox or a durable workflow for those.

## FAQ

### Does exactly-once guarantee exactly-once delivery?

No. It guarantees at most one committed PostgreSQL effect for each stable action identity, under the documented transaction contract. A callback can run again after rollback; external HTTP requests need provider-side idempotency or an outbox.

### How do I retry an AI agent tool call after a timeout?

Retry `commit(actionId)` or `propose` with the original idempotency key and payload. If a commit succeeded but the response was lost, the persisted receipt is returned. A new key would identify a different logical action.

### Does a hold reserve inventory or an appointment?

No. It records a validated intention with an expiry. The commit callback must recheck the domain invariant in PostgreSQL. Use a domain reservation mechanism if actual inventory must be held.

### Does the MCP adapter require permission or approval?

The host must authenticate the caller, bind the scope and idempotency key, and enforce its own approval policy. MCP tool annotations do not enforce permissions.

### How does it compare with a durable workflow engine?

exactly-once provides a small transaction-level action protocol, not durable multi-step orchestration. Use Temporal, Restate or another workflow engine for durable coordination across services, and transaction-local invariants where the database effect happens.

## Evidence

The [v0.3.2 release](https://github.com/roddcode/exactly-once/releases/tag/v0.3.2) fixes false successful transactions when PostgreSQL returns a ROLLBACK command tag to COMMIT. The [real PostgreSQL regression](https://github.com/roddcode/exactly-once/blob/v0.3.2/test/integration/pg-resilience.test.ts) exercises a swallowed SQL error, a connection termination and a simulated lost commit response. [Concurrency tests](https://github.com/roddcode/exactly-once/tree/v0.3.2/test/concurrency) and the [MCP retry example](https://github.com/roddcode/exactly-once/tree/v0.3.2/examples/mcp-retry) are executable evidence; see the [CI matrix](https://github.com/roddcode/exactly-once/actions/workflows/ci.yml).

## Docs

- [How to make AI agent tool calls idempotent in PostgreSQL](docs/agent-retries.md): failure modes, stable identities, retry recovery and a reproducible PostgreSQL example.
- [`docs/architecture.md`](docs/architecture.md): protocol, guarantees, data model, adapters, why not X.
- [`docs/errors.md`](docs/errors.md): error codes and how to handle each one.
- [`docs/mcp.md`](docs/mcp.md): MCP server — tools, errors, agent flow.
- [`docs/release.md`](docs/release.md): release and trusted-publishing checklist.

## Related project

[reactive-fsm](https://github.com/roddcode/reactive-fsm) controls which tools are advertised at each agent state. It is independent of this library: tool visibility is not authorization, and neither library replaces domain policy.

## Development

| Command | What it does |
|---|---|
| `pnpm db:up` | Start PostgreSQL (docker compose, port 5433) |
| `pnpm test` | Unit tests (no database) |
| `pnpm test:db` | Full suite against a real PostgreSQL (run `pnpm db:up` first) |
| `pnpm test:coverage` | Full suite with a coverage report |
| `pnpm typecheck` | Strict TypeScript |
| `pnpm lint` | Biome |
| `pnpm build` | tsdown (ESM + CJS + d.ts) |
| `pnpm smoke:mcp` | Exercise the built `exactly-once/mcp` subpath |
| `pnpm validate:package` | publint + are-the-types-wrong |

## License

MIT

---

Maintained by [Alejandro Alvarado](https://roddcode.com).
