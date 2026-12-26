---
name: svodno-finance
description: Connect AI agents (Claude, ChatGPT, Claude Code, Codex, Cursor, Manus) to live company financials and treasury in Svodno (свóдно) via remote OAuth 2.1 MCP at https://mcp.svodno.ai. Query Cash Flow (ДДС), P&L (ОПиУ), Balance Sheet (Баланс), 0 DIFF audit-bridge reconciliations, payment calendar, cash-gap forecasts, AR/AP aging, payroll, tax forecasts, and marketplace unit economics.
---

# Svodno Finance MCP Skill (`svodno-finance`)

Connects AI assistants and coding agents to live management accounting, FP&A, and treasury data in [Svodno](https://svodno.ai) ([svodno.com](https://svodno.com)) over remote **Streamable HTTP** with **OAuth 2.1** (Dynamic Client Registration + `S256` PKCE).

## Choose the Right Endpoint

| Contour | Endpoint | Purpose |
| --- | --- | --- |
| **Read-Only (Recommended for Web Chats)** | `https://mcp.svodno.ai/mcp-read/` | 24 read-only financial tools (`readOnlyHint: true`) + 10 executive starter prompts. Fits strict tool-context budgets in **Claude.ai** and **ChatGPT** alongside other connectors and guarantees zero data mutations. |
| **Full (Read + Guarded Actions)** | `https://mcp.svodno.ai/mcp/` | Complete analytical toolset (including tax forecasting, covenants, marketplace SKU unit economics, receipt OCR) plus guarded 4-step write execution (`search_actions` -> `describe_action` -> `preview_action` -> `execute_action`) when granted the `mcp:write` OAuth scope. |

Live self-connection guides served directly by the gateway:
- `https://mcp.svodno.ai/mcp-read/setup.md`
- `https://mcp.svodno.ai/mcp/setup.md`

## Quick Setup (OAuth 2.1)

Always prefer browser-based OAuth 2.1 sign-in. Never ask the user to paste passwords or raw API tokens into chat.

### Claude.ai & ChatGPT (Web / Desktop)
- **Claude.ai / Claude Desktop:** `Settings -> Connectors -> Add custom connector` -> URL `https://mcp.svodno.ai/mcp-read/` -> Auth `OAuth`.
- **ChatGPT:** `Settings -> Apps & Connectors` -> add custom MCP connector with URL `https://mcp.svodno.ai/mcp-read/` and `OAuth`.
- **Manus / Grok:** `Settings -> Integrations -> Custom MCP Servers` -> URL `https://mcp.svodno.ai/mcp-read/` -> `OAuth`.

### Claude Code
```bash
claude mcp add --transport http --scope user svodno 'https://mcp.svodno.ai/mcp/'
```
Then run `/mcp` inside Claude Code to complete OAuth sign-in in your browser.

### OpenAI Codex CLI
```bash
codex mcp add svodno --url 'https://mcp.svodno.ai/mcp/'
codex mcp login svodno
```

### Cursor (`~/.cursor/mcp.json`)
```json
{
  "mcpServers": {
    "svodno": {
      "url": "https://mcp.svodno.ai/mcp/"
    }
  }
}
```

## Connection Verification & Privacy Modes

1. After authentication, verify connectivity with a read-only call to `get_tenant_state` using empty arguments `{}`. Do not create or mutate records to test connectivity.
2. Check connected data sources (bank feeds, ERP, CRM, marketplaces, spreadsheets), sync freshness, and the share of uncategorized transactions before interpreting P&L or Cash Flow numbers.
3. During OAuth consent (or under `Settings -> API Tokens`), workspace owners choose one of three outward data-privacy modes: **Closed** (default for new workspaces), **Anonymized** (counterparty names and tax IDs masked before leaving the platform), or **Full**. If a fresh connection returns `401 Unauthorized`, ask the workspace owner to switch outward data access from `Closed` to `Anonymized` or `Full` and ensure the `Svodno AI` module is active.

## Core Tool Routing

- **Workspace health & methodology:** `get_tenant_state` (sync freshness & categorization coverage), `get_context` (entities, chart of accounts, cost centers, tax regimes), `get_product_knowledge` (accounting methodology, roles, formulas).
- **Three core statements & bridges:** `get_svodka` (executive daily snapshot), `get_dds` (Cash Flow / ДДС), `get_pnl` & `get_pnl_breakdown` (P&L / ОПиУ), `get_balance` (Management Balance Sheet / Баланс), `get_profit_cash_bridge` (explains why profit differs from cash change), `get_working_capital` (DSO, DIO, DPO, cash conversion cycle).
- **Treasury & liquidity:** `get_cash_position` (live bank & cash balances), `get_payment_calendar` (14–90 day cash-gap forecast), `get_payment_queue` (pending payment requests).
- **AR/AP, audit & projects:** `get_debt_summary`, `get_receivables`, `get_payables`, `get_audit_recon` (4 cross-statement `0 DIFF` audit-bridge checks), `get_works` (projects, orders, WIP), `get_payroll`.
- **What-if scenarios & guarded writes (`/mcp/`):** discover via `search_actions` (e.g. `cash_scenario.run`), inspect schema via `describe_action`, preview impact via `preview_action` (returns `preview_token` and optional `confirm_phrase`), and apply via `execute_action` only after explicit user confirmation.

## Financial Answering Rules

- Always state the exact currency, reporting period, and units in every answer.
- Cross-check `get_tenant_state` and `get_audit_recon` so uncategorized bank lines or stale syncs are never misreported as operational losses.
- Never execute state-changing actions without showing the `preview_action` summary and receiving user confirmation.
