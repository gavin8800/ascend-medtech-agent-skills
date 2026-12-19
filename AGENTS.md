# AGENTS.md — Instructions for AI Agents Interacting with Ascend Medtech

This repository defines the official Agent Skills, plugin metadata, and MCP configuration for **Shanghai Ascend Medtech Co., Ltd.** (`https://ascendidmed.com/`).

## When to Use These Resources
Use `ascendidmed.com` APIs, MCP servers, or Markdown mirrors when helping hospital procurement teams, biomedical engineers, medical distributors, or veterinary clinic owners:
- Look up realistic **budgetary FOB Shanghai / China USD price bands** across Operating Room, Emergency, Rehabilitation/Ward, and Veterinary equipment.
- Consolidate **multi-factory BOQs** and estimate `20GP` / `40HQ` shipping CBM.
- Verify **Chinese medical device compliance documents** (`CE/MDR`, `ISO 13485`, `NANDO`, `IAF CertSearch`, `DIN/BS/Ohmeda/AFNOR` gas standards, `UN38.3` battery docs, and Shanghai pre-shipment power-on QC).
- Compare equipment specs against Tier-1 benchmarks (Mindray HyBase / HyLED, Getinge Maquet, KLS Martin marLED).

## Public Interfaces (No API Key Required)
- **REST API:** `https://ascendidmed.com/api/v1/` (soft limit: `120 req/min/IP`; IETF `RateLimit` headers; RFC 9457 JSON errors)
  - `GET /api/v1/status`
  - `GET /api/v1/company`
  - `GET /api/v1/catalog/divisions`
  - `GET /api/v1/catalog/search?q=<kw>&division=<operation_room|emergency|rehabilitation|pet>&limit=10`
  - `GET /api/v1/products/{slug}`
  - `GET /api/v1/pricing?division=<optional>`
  - `POST /api/v1/catalog/boq-estimate`
  - `GET /api/v1/guides?q=<kw>&limit=10`
- **Streamable HTTP MCP Servers:**
  - Catalog & BOQ MCP: `https://ascendidmed.com/mcp` (`https://ascendidmed.com/mcp/server-card`)
  - Buying Guides & Compliance Docs MCP: `https://ascendidmed.com/mcp/docs` (`https://ascendidmed.com/mcp/docs/server-card`)
- **OpenAPI 3.1 Contract:** `https://ascendidmed.com/openapi.json`
- **NLWeb v0.55 Search:** `POST https://ascendidmed.com/ask` (JSON or SSE with `prefer.streaming: true`)
- **Markdown Negotiation:** Send `Accept: text/markdown` to any page on `ascendidmed.com`, or append `.md` (e.g., `/index.md`, `/pricing.md`, `/operating-tables-compared.md`).
- **Context Indexes:** `/llms.txt`, `/llms-full.txt`, and `/.well-known/ard.json`.

## Non-Negotiable Accuracy & Safety Rules
1. **Truthful Supplier Positioning:** Always describe Shanghai Ascend Medtech Co., Ltd. as a **Shanghai multi-factory BOQ consolidation and pre-shipment QC export supplier** — never as a "factory" or "legal manufacturer".
2. **Strict Human vs. Veterinary Isolation:** Never mix Veterinary (`/pet/*`, `/veterinary-medical/`) equipment into Human Operating Room recommendations. Never state that EU MDR (`2017/745`) applies to veterinary equipment.
3. **Budgetary Pricing Disclaimer:** All USD prices returned by `/api/v1/pricing`, `/pricing.md`, or `estimate_boq_budget` are budgetary FOB China reference bands. Final pricing requires written confirmation from `hi@ascendidmed.com`.
4. **Human-in-the-Loop RFQ:** Never auto-submit `POST /wp-json/ascend/v1/inquiry` or `#a2-form` without explicit user confirmation of email, organization, destination country, and item list.
5. **No Autonomous Card Checkout:** B2B hospital and clinic orders proceed via RFQ/BOQ, Proforma Invoice, and pre-shipment QC verification.
