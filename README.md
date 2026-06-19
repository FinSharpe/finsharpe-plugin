# FinSharpe MCP

One Claude Code plugin that bundles FinSharpe's five hosted MCP servers for Indian
capital-markets work. Install the whole stack with a single command instead of pasting
five connector URLs.

## Servers

| Server | Purpose |
| --- | --- |
| `finsharpe-gpt` | FinSharpeGPT (tradekit) — endpoint discovery, scanners, symbol resolution, market overview, stock & MF reports. |
| `finsharpe-filings` | Semantic retrieval over Indian-listed-company filings — concall transcripts, investor presentations, and annual reports. |
| `finsharpe-screener` | Equity and mutual-fund screening — strategies, columns, industries, and symbol/scheme resolution. |
| `finsharpe-quant` | Portfolio quant — covariance, efficient frontier, return/risk metrics, and optimizers (HRP, HERC, NCO, risk budgeting, etc.). |
| `finsharpe-backtesting` | Signal and optimizer backtests, walk-forward cross-validation, and run comparison/inspection. |

## Install (Claude Code)

This repo is private, so teammates install it straight from the private git URL (or a
local clone). Run these in Claude Code:

```text
/plugin marketplace add <local path or git URL>
/plugin install finsharpe-mcp@finsharpe
/reload-plugins
```

`<local path or git URL>` is either a path to a local clone of this repo or the private
git URL (HTTPS or SSH). Each teammate needs working git access to the private repo for
the `marketplace add` step to succeed — `gh auth login`, a credential in the OS keychain,
or an SSH key loaded in `ssh-agent`.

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
