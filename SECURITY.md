# Security

Report potential vulnerabilities privately to `roddcode.dev@gmail.com` with the affected version, a minimal reproduction and the impact. Do not include secrets, database dumps or customer data.

The latest release is the supported version. The library guarantees PostgreSQL-local transaction semantics under its documented contract; it does not authenticate tenants, authorize callbacks or sandbox their SQL. See [architecture](docs/architecture.md) and [MCP security and operations](docs/mcp.md#security-and-operations).

There is no bug bounty or guaranteed response time.
