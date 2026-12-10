# MCP server catalog

A starter list of widely useful MCP servers. **Verify each against current upstream docs before adopting** — the ecosystem moves fast.

> ⚠️ Inclusion ≠ endorsement of security posture. Always run [`mcp-security-reviewer`](../skills/examples/mcp-security-reviewer/SKILL.md) before connecting a new server.

## Code & repos

| Server | What it exposes | Risk | Notes |
|---|---|---|---|
| `github` | repos, issues, PRs, files, search | Medium–High | Scope PAT carefully (`repo:read` vs `repo`) |
| `gitlab` | similar to github | Medium–High | Same scoping advice |
| `git` | local git operations | Medium | Read-only mode is much safer |

## Deployment & hosting

| Server | What it exposes | Risk | Notes |
|---|---|---|---|
| `floo` | deploy and run production web apps: hosting, Postgres, auth, scheduled jobs, storage | High | Remote server; scope the key to one org and gate deploys and env changes |

- **Floo** ([docs](https://getfloo.com/docs/guides/mcp), remote endpoint `https://api.getfloo.com/mcp`, Streamable HTTP, OAuth or `Authorization: Bearer` with a Floo API key, e.g. `FLOO_KEY`): 40 tools for building and running production web apps with an agent, covering hosting, managed Postgres, sign-in for people and agents, scheduled jobs, file storage, secrets/env, and logs.
- **Risk: High.** Unlike read-only catalog entries, these tools can change what is running in production and touch app data and secrets, so a compromised or prompt-injected agent could deploy code, alter environment variables, or read logs and data it should not.
- **Scoping / least-privilege:** connect it to a dedicated, non-production org first, use a key scoped to that org, keep production keys out of agent configs, and require human approval for deploys, env/secret changes, member changes, and anything affecting billing, per [`mcp_security_checklist.md`](../checklists/mcp_security_checklist.md).
- **Production use:** disclosed affiliation, this entry was submitted by the Floo team, who run Floo in production; it is not an independent production endorsement, so verify against the upstream docs and your own trial before adopting.

## Local environment

| Server | What it exposes | Risk | Notes |
|---|---|---|---|
| `filesystem` | read/write within allow-listed roots | Medium–High | Allow-list is critical; never grant `/` |
| `shell` (varies) | run commands | Critical | Almost always wants approval gates |
| `sqlite` / `postgres` | query (and sometimes write) | Medium–High | Read-only DSN strongly preferred |

## Web & data

| Server | What it exposes | Risk | Notes |
|---|---|---|---|
| `fetch` | HTTP GET of arbitrary URLs | Medium | Treat output as untrusted |
| `playwright` / `browser` | drive a real browser | High | Big attack surface; sandbox |
| `tavily` / `serpapi` | web search | Low–Medium | Mostly read-only |

## Productivity

| Server | What it exposes | Risk | Notes |
|---|---|---|---|
| `notion` | pages, databases | Medium | Workspace scoping matters |
| `slack` | channels, DMs, posts | Medium–High | Posting is high risk |
| `gmail` / `email` | read + send | High | Send must be gated |
| `gcal` / `calendar` | read + write events | Medium | Decline auto-creates |

## Knowledge / RAG

| Server | What it exposes | Risk | Notes |
|---|---|---|---|
| `docs` (custom) | curated doc index | Low | Build your own for internal docs |
| `chroma` / `pgvector` | vector store | Low–Medium | Sanitize queries |

## How to add to this catalog

PR welcome. Each entry must include:

- Name + canonical source URL
- Capabilities (tool list)
- Risk assessment (with reasoning)
- Notes on scoping / least-privilege
- Whether you've actually used it in production
