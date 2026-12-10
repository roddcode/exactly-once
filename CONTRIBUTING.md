# Contributing

Use Node 22.13+ and the pnpm version in `package.json`. PostgreSQL 15+ is required for integration tests.

```bash
pnpm install --frozen-lockfile
pnpm lint
pnpm typecheck
pnpm test
pnpm db:up
pnpm test:coverage
pnpm build
pnpm smoke:mcp
pnpm example:mcp-retry
pnpm validate:package
```

Use only a disposable database for tests and examples. Set `TEST_DATABASE_URL` for integration tests or `DATABASE_URL` for the MCP example if not using Docker Compose.

A bug fix should include a regression demonstrating the original failure. Changes to transactions, idempotency or expiry need tests against PostgreSQL, not only mocks. See [architecture](docs/architecture.md) for the contract and [release checklist](docs/release.md) for publishing.

Keep policy in the domain and the protocol small. Do not add a driver dependency or broaden the exactly-once guarantee without evidence.
