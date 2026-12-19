# Shanghai Ascend Medtech — Official AI Agent Skills & MCP Plugin

Official public Agent Skills, `AGENTS.md`, `plugin.json`, and MCP configuration for **Shanghai Ascend Medtech Co., Ltd.** ([ascendidmed.com](https://ascendidmed.com/)).

> **Company Role:** Shanghai multi-factory BOQ consolidation and pre-shipment QC export supplier (NOT a factory or legal manufacturer). All legal-manufacturer CE/MDR and ISO 13485 certificates are verified per model before balance payment. Human medical device regulations (such as EU MDR 2017/745) apply strictly to human devices and never to veterinary equipment.

## Install Skills (`skills.sh`)

```bash
# List available skills
npx skills add gavin8800/ascend-medtech-agent-skills --list

# Install all 3 procurement skills
npx skills add gavin8800/ascend-medtech-agent-skills

# Install one specific skill for Claude Code / Cursor / compatible agents
npx skills add gavin8800/ascend-medtech-agent-skills --skill ascend-boq-lookup
```

## Included Skills (`skills/`)

| Skill | Purpose |
| :--- | :--- |
| [`ascend-boq-lookup`](skills/ascend-boq-lookup/SKILL.md) | Search indexable hospital, emergency, rehab, and veterinary equipment; fetch budgetary FOB Shanghai USD price bands; calculate BOQ totals and 20GP/40HQ container CBM fit. |
| [`ascend-compliance-check`](skills/ascend-compliance-check/SKILL.md) | Walk buyers through legal-manufacturer CE/MDR & ISO 13485 checks (NANDO/IAF), gas/voltage/CAD site prep, UN38.3 battery docs, and Shanghai power-on QC before 70% balance release. |
| [`ascend-rfq-prepare`](skills/ascend-rfq-prepare/SKILL.md) | Gather required BOQ specs (email, models, quantities, country, gas/voltage standard) and prepare a human-confirmed RFQ — never auto-submits without user confirmation. |

## Public Agent Interfaces (No API Key Required)

- **Agent & API Docs Portal:** <https://ascendidmed.com/docs/>
- **REST API Base (120 req/min/IP):** `https://ascendidmed.com/api/v1/` ([OpenAPI 3.1](https://ascendidmed.com/openapi.json))
- **Catalog & BOQ MCP Server (Streamable HTTP):** `https://ascendidmed.com/mcp` ([server-card](https://ascendidmed.com/mcp/server-card))
- **Buying Guides & Compliance Docs MCP Server:** `https://ascendidmed.com/mcp/docs` ([server-card](https://ascendidmed.com/mcp/docs/server-card))
- **NLWeb v0.55 Search:** `POST https://ascendidmed.com/ask` (JSON or SSE streaming)
- **WebMCP (In-Browser):** Loaded via `document.modelContext.registerTool()` at <https://ascendidmed.com/agent/webmcp.js>
- **Discovery Manifests:** [`ard.json`](https://ascendidmed.com/.well-known/ard.json) · [`ai-catalog.json`](https://ascendidmed.com/.well-known/ai-catalog.json) · [`api-catalog` (RFC 9727)](https://ascendidmed.com/.well-known/api-catalog) · [`agent-card.json` (A2A)](https://ascendidmed.com/.well-known/agent-card.json) · [`llms.txt`](https://ascendidmed.com/llms.txt) · [`llms-full.txt`](https://ascendidmed.com/llms-full.txt) · [`pricing.md`](https://ascendidmed.com/pricing.md)

## Connect MCP (`mcp.json`)

```json
{
  "mcpServers": {
    "ascend-medtech-catalog": {
      "url": "https://ascendidmed.com/mcp"
    },
    "ascend-medtech-docs": {
      "url": "https://ascendidmed.com/mcp/docs"
    }
  }
}
```

## Direct Sourcing Desk Contact

- **Website / BOQ Upload:** <https://ascendidmed.com/contact/>
- **Email:** `hi@ascendidmed.com`
- **Phone / WhatsApp:** `+86 139 1547 2377` (<https://wa.me/8613915472377>)
- **Office:** Shanghai, China (Mon–Fri, 09:00–18:00 UTC+8)
- **License:** MIT
