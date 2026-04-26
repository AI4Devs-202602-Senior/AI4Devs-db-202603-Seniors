---
name: mcp-postgres-setup
description: Configure the official @modelcontextprotocol/server-postgres in a project's .mcp.json so other agents can query the dockerized DB through MCP. Use when bootstrapping a new project or onboarding an additional environment.
---

# Postgres MCP server setup

## Recommended server

`@modelcontextprotocol/server-postgres` — official, npx-runnable, read-mostly default. Other options exist (`pg-mcp`, `postgres-mcp-pro`) but the official one is the safest default for an inspector role.

## `.mcp.json` shape (project-scoped)

```json
{
  "mcpServers": {
    "lti-postgres": {
      "command": "npx",
      "args": [
        "-y",
        "@modelcontextprotocol/server-postgres",
        "postgresql://${DB_USER}:${DB_PASSWORD}@localhost:${DB_PORT}/${DB_NAME}"
      ],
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

## Why every value is `${...}`

- The file is safe to commit because no literals leak.
- `claude` (and other MCP-aware clients) interpolates `${VAR}` from the shell env at server-spawn time. Combine with a project-local `.env` loader (most shells / direnv) and the secrets stay in `.env`.
- If you need to support a developer who doesn't load `.env` automatically, document the one-liner: `set -a; source .env; set +a; claude`.

## Naming

- Server name (`lti-postgres` here) is referenced by other agents — keep it stable and project-scoped (don't name it `postgres`, which collides if multiple projects share an MCP client).
- Use a project prefix if you might run two databases.

## Permissions stance

- The official server supports both read and write. For an analytics or inspector role, prefer a Postgres role with `SELECT`-only grants and reference that role's credentials.
- For `/erd2sql` Phase 5, the same role used by the app (`DB_USER`) is fine because all writes happen inside a `BEGIN`/`ROLLBACK`.

## Verifying the server is reachable

```bash
# Will fail fast if npx/network or DB are unavailable
npx -y @modelcontextprotocol/server-postgres --help
```

To test the actual connection, restart the MCP host (Claude Code: `/mcp` to list, then re-enable) and run a trivial query through the agent.

## Multi-environment

If you have `dev`, `staging`, and `prod`, declare three entries (`lti-postgres-dev`, `lti-postgres-staging`, `lti-postgres-prod`) and let the agent pick by name. Never read prod through an automated pipeline by default — gate `lti-postgres-prod` behind an explicit opt-in flag in your orchestrator.
