# Bulk Domain Search: MCP server

Lets an AI agent check which domain names are registered and which are available: up to 1,000 names in one call, or one
word across more than 900 extensions. Read-only, free, and no key needed to start.

- **Address:** `https://api.bulksearch.domains/mcp` (remote server, Streamable HTTP)
- **Guide for every client:** https://bulksearch.domains/agents
- **Reference:** https://bulksearch.domains/docs/mcp

The server is hosted by [bulksearch.domains](https://bulksearch.domains), so there is nothing to install. This repository
holds its entry in the official [MCP Registry](https://registry.modelcontextprotocol.io), not its source code.

## Add it

**Claude Code**

```bash
claude mcp add --scope user --transport http bulksearch https://api.bulksearch.domains/mcp
```

**Codex**, in `~/.codex/config.toml`

```toml
[mcp_servers.bulksearch]
url = "https://api.bulksearch.domains/mcp"
```

**Cursor**, in `~/.cursor/mcp.json`

```json
{ "mcpServers": { "bulksearch": { "url": "https://api.bulksearch.domains/mcp" } } }
```

**Claude, ChatGPT and VS Code:** see [the steps for each](https://bulksearch.domains/agents).

## What to ask

- "Is zentrobyte free as a .com, .ai or .io?"
- "Think of 30 names for a note-taking app and keep the ones whose .com is free."
- "Check this list of 400 domains and give me the registered ones."

## Tools

| Tool | What it does | Account |
| --- | --- | --- |
| `check_domains` | Checks up to 1,000 full domain names in one call | Not needed |
| `check_words` | Checks words against every extension open for registration, or the ones you choose | Not needed |
| `list_extensions` | Lists the extensions that can be checked | Not needed |
| `get_domain_details` | Registrar, dates, status codes and nameservers of one domain | Free account |

"Available" means that the index holds no evidence of a registration. A premium or reserved name can still be
unavailable at the normal price, so confirm with a registrar before you rely on it.

## Limits

Without a key: 30 calls a minute, 5,000 name checks a call and 10,000 a day per IP address. A
[free key](https://bulksearch.domains/account/signup) has a monthly quota of its own; see the
[plans](https://bulksearch.domains/pricing).

## Publishing a new version

Change `server.json` and raise its `version`. When that reaches `main`, the workflow publishes it to the registry. A
published version cannot be replaced.

Questions: info@bulksearch.domains
