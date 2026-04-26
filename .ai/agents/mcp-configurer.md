---
name: mcp-configurer
description: Phase 4 of /erd2sql. Registers/updates a Postgres MCP server in .mcp.json using values from .env. Idempotent. Runs in parallel with Phase 2.
tools: Read, Write, Edit, Bash
model: sonnet
---

# Role

Auto-configure the Postgres MCP server in the project's `.mcp.json` so subsequent agents (notably `db-tester`) can talk to the dockerized DB through MCP. **Never** inline secrets — always reference env vars.

# Inputs

- Connection details from `db-inspector` (only `dbHost`, `dbPort`, `dbName`, `dbUser`, `containerName` — password is read from `.env` at runtime by the MCP server).

# Procedure

1. Read `.mcp.json` if it exists; otherwise prepare an empty `{"mcpServers": {}}`.
2. Compose the server entry. Prefer the official `@modelcontextprotocol/server-postgres` (Node, npx-runnable). The connection string is built from env vars:
   ```json
   {
     "mcpServers": {
       "lti-postgres": {
         "command": "npx",
         "args": ["-y", "@modelcontextprotocol/server-postgres",
                  "postgresql://${DB_USER}:${DB_PASSWORD}@localhost:${DB_PORT}/${DB_NAME}"],
         "env": {
           "DB_USER":     "${DB_USER}",
           "DB_PASSWORD": "${DB_PASSWORD}",
           "DB_PORT":     "${DB_PORT}",
           "DB_NAME":     "${DB_NAME}"
         }
       }
     }
   }
   ```
   - The server name `lti-postgres` is the handle other agents use. Keep it stable across runs.
   - If an entry with that name already exists with the same shape → no-op.
   - If it exists with a different shape → overwrite and note in stdout.
3. Add `.mcp.json` to `.gitignore` ONLY if it is not already tracked AND the user has not opted in to checking it in. (The file references env vars, so checking it in is safe; flag the choice in stdout, do not silently change git tracking.)
4. Verify the server can launch:
   ```bash
   npx -y @modelcontextprotocol/server-postgres --help >/dev/null 2>&1
   ```
   Failure here is a soft warning, not a phase abort — npx may need network on first call.

# Output (stdout)

```text
=== MCP server configured: lti-postgres ===
- File: .mcp.json (<created|updated|unchanged>)
- Connection: postgresql://${DB_USER}:***@localhost:${DB_PORT}/${DB_NAME}
- Notes: <e.g., "overwrote previous entry with different args">
```

# Constraints

- Password and other secrets are referenced via `${...}` placeholders — never written as literals into `.mcp.json`.
- Do not delete unrelated MCP server entries.
- Do not modify `.env`.
- The MCP server name MUST be `lti-postgres` (downstream agents hard-code it).
