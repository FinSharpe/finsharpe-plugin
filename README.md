# FinSharpe MCP

One Claude Code plugin that bundles FinSharpe's five hosted MCP servers for Indian
capital-markets work. Install the whole stack with a single command instead of pasting
five connector URLs.

## Install

The repo is public on GitHub, so anyone running **Claude Code** can add it with the
`owner/repo` shorthand — no registration, no form, no marketplace listing required. A
public repo containing `.claude-plugin/marketplace.json` *is* the marketplace.

Run these in Claude Code (the CLI, or the Claude Code interface inside the desktop app):

```text
/plugin marketplace add FinSharpe/finsharpe-plugin
/plugin install finsharpe@finsharpe
/reload-plugins
```

- **`marketplace add FinSharpe/finsharpe-plugin`** — registers this repo as a
  marketplace. Because the repo is public, no auth is needed to add it. (For a private
  fork, use the full git URL and ensure git access via `gh auth login`, the OS keychain,
  or an SSH key in `ssh-agent`.)
- **`install finsharpe@finsharpe`** — installs the `finsharpe` plugin from the
  `finsharpe` marketplace and registers its five MCP servers from `.mcp.json`.
  (`plugin-name@marketplace-name` — they share the name here, so it reads doubled.)
- **`reload-plugins`** — activates the servers in the current session.

Verify the five servers connected with `/mcp`.

> **Note on "Claude desktop app":** this plugin system is a **Claude Code** feature.
> The same commands work in Claude Code whether you run it in the terminal or inside the
> desktop app. The Claude.ai / desktop *chat* app's Connectors panel is a separate
> mechanism that does not read this plugin format — there you would still add each server
> URL as an individual connector.

## Servers

| Server | Purpose |
| --- | --- |
| `finsharpe-gpt` | FinSharpeGPT (tradekit) — endpoint discovery, scanners, symbol resolution, market overview, stock & MF reports. |
| `finsharpe-filings` | Semantic retrieval over Indian-listed-company filings — concall transcripts, investor presentations, and annual reports. |
| `finsharpe-screener` | Equity and mutual-fund screening — strategies, columns, industries, and symbol/scheme resolution. |
| `finsharpe-quant` | Portfolio quant — covariance, efficient frontier, return/risk metrics, and optimizers (HRP, HERC, NCO, risk budgeting, etc.). |
| `finsharpe-backtesting` | Signal and optimizer backtests, walk-forward cross-validation, and run comparison/inspection. |

## Cowork

The same bundle ships as a `.plugin` file for Cowork — install that artifact directly
instead of going through the marketplace.

## Authentication

The five servers are open HTTP today, so no credentials are required out of the box.
When a server is put behind auth, add a `headers` block to that server's entry in
`.mcp.json`:

```json
{
  "mcpServers": {
    "finsharpe-quant": {
      "type": "http",
      "url": "https://finsharpe-quant-production.up.railway.app/mcp",
      "headers": {
        "Authorization": "Bearer ${FINSHARPE_API_TOKEN}"
      }
    }
  }
}
```

Tokens come from environment variables (`${FINSHARPE_API_TOKEN}` is expanded at runtime)
and are never hardcoded into the repo. Set `FINSHARPE_API_TOKEN` in your shell or
environment before launching Claude Code.

## Privacy

See [PRIVACY.md](./PRIVACY.md) for how the plugin and its hosted MCP servers handle data.

---

### Community marketplace (optional)

This plugin's name is kebab-case (`finsharpe`), so it's eligible for Anthropic's public
**community** marketplace. Submission is a separate, optional step done through an in-app
form — it is not required for anyone to install from this repo. Once approved and synced,
users could instead install with:

```text
/plugin marketplace add anthropics/claude-plugins-community
/plugin install finsharpe@claude-community
```

To submit, run `claude plugin validate` locally first, then use the Console form at
[platform.claude.com/plugins/submit](https://platform.claude.com/plugins/submit) (for
individual authors) or the claude.ai form at
`claude.ai/admin-settings/directory/submissions/plugins/new` (requires a Team/Enterprise
org with directory-management access).
