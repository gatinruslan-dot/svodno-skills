# <img src="assets/mcp-icon.svg" alt="Svodno" width="32" height="32" align="top" /> Svodno Finance MCP & Agent Skill (`svodno-skills`)

Official agent skill (`SKILL.md`) and remote **Model Context Protocol (MCP)** server manifests for **[Svodno](https://svodno.ai)** ([svodno.com](https://svodno.com)), a management accounting, FP&A, and treasury platform for growing businesses and multi-entity groups.

Connect **Claude**, **ChatGPT**, **Claude Code**, **OpenAI Codex**, **Cursor**, **VS Code**, and **Manus** directly to live **Cash Flow (ДДС)**, **P&L (ОПиУ)**, **Management Balance Sheet (Баланс)**, **0 DIFF audit-bridge reconciliations**, and **14–90 day payment calendars** over **Streamable HTTP + OAuth 2.1 (`S256` PKCE)**.

## Remote MCP Endpoints

| Contour | URL | Tools & Safety |
| --- | --- | --- |
| **Read-Only** | `https://mcp.svodno.ai/mcp-read/` | **24 read-only tools** (`readOnlyHint: true`) + **10 executive prompts**. Designed for **Claude.ai** and **ChatGPT** web/desktop chats; zero write capability. |
| **Full** | `https://mcp.svodno.ai/mcp/` | Complete FP&A, tax, and marketplace analytics + **4-step guarded write rail** (`search_actions` -> `describe_action` -> `preview_action` -> `execute_action`) gated by OAuth scope `mcp:write`. |

### Built-in Data Governance
- **Row-Level Isolation:** tenant context is bound cryptographically to the user's OAuth 2.1 token (`PostgreSQL FORCE RLS`); tools never accept arbitrary `tenant_id` parameters.
- **Anonymized Mode on Consent:** workspace owners can select **Anonymized** mode right on the OAuth consent screen so counterparty names and tax identifiers are masked before reaching external LLMs.

---

## Install Agent Skill (`skills.sh`)

```bash
npx skills add gatinruslan-dot/svodno-skills
```

## Connect MCP Server in 30 Seconds

### Claude.ai & Claude Desktop
1. Open `Settings -> Connectors -> Add custom connector`.
2. Enter `https://mcp.svodno.ai/mcp-read/` and select `OAuth`.
3. Approve access in your browser and select **Anonymized** or **Full** outward data mode.

### ChatGPT
1. Open `Settings -> Apps & Connectors`.
2. Add an MCP connector with URL `https://mcp.svodno.ai/mcp-read/` and `OAuth` authentication.

### Claude Code
```bash
claude mcp add --transport http --scope user svodno 'https://mcp.svodno.ai/mcp/'
```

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

---

## Example Executive & CFO Prompts

1. **Profit vs. Cash Bridge:** *"Compare net profit in P&L with net cash flow for last month and break down how much cash was absorbed by AR, inventory, and AP."* (`get_pnl`, `get_dds`, `get_profit_cash_bridge`)
2. **30-Day Cash-Gap Check:** *"Check our payment calendar and bank balances for the next 30 days: are there any projected cash deficits and which flexible payment requests can be shifted?"* (`get_cash_position`, `get_payment_calendar`, `get_payment_queue`)
3. **Overdue Receivables:** *"List our top 10 overdue customers and their share of total accounts receivable."* (`get_debt_summary`, `get_receivables`)
4. **0 DIFF Cross-Statement Audit:** *"Run all 4 audit-bridge reconciliations for the quarter and explain any discrepancy down to the source entry."* (`get_audit_recon`, `get_tenant_state`)
5. **Dividend Stress Scenario:** *"Simulate paying out 3.0M in dividends next week assuming customer collections slip by 10 days."* (`cash_scenario.run`)

---

## Links & Documentation

- AI Ecosystem: [https://svodno.ai](https://svodno.ai)
- Platform & Documentation: [https://svodno.com](https://svodno.com) · [MCP Connector](https://svodno.com/mcp/) · [AI Analyst](https://svodno.com/ai/) · [API & Security](https://svodno.com/api/)
- Agent Self-Setup Guides: [mcp-read/setup.md](https://mcp.svodno.ai/mcp-read/setup.md) · [mcp/setup.md](https://mcp.svodno.ai/mcp/setup.md)
- Discovery Metadata: [OAuth Authorization Server](https://mcp.svodno.ai/.well-known/oauth-authorization-server) · [MCP Card](https://svodno.com/.well-known/mcp.json) · [A2A Agent Card](https://svodno.com/.well-known/agent-card.json)
- Legal: [Privacy Policy](https://svodno.com/privacy/) · [Terms of Service](https://svodno.com/offer/)
- Support: `support@svodno.ai`

## License

MIT
