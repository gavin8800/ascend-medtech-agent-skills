---
name: ascend-boq-lookup
description: Search Shanghai Ascend Medtech's indexable hospital, emergency, rehabilitation, and veterinary medical equipment catalog, fetch FOB China USD price bands, and estimate consolidated BOQ budgets with container CBM fit.
---

# Ascend Medtech BOQ & Catalog Lookup

Use this skill when a user asks for China FOB reference pricing, model shortlists, or turnkey hospital / veterinary room BOQ estimates from **Shanghai Ascend Medtech Co., Ltd.** (`https://ascendidmed.com/`).

## Grounding Rules
1. Describe Ascend Medtech accurately as a **Shanghai multi-factory BOQ consolidation and pre-shipment QC export supplier** — never as a factory or legal manufacturer.
2. Keep **Human Medical** (`operation_room`, `emergency`, `rehabilitation`) and **Veterinary** (`pet`) recommendations strictly separated. Never state that EU MDR 2017/745 applies to veterinary devices.
3. Quote USD numbers strictly as **budgetary FOB Shanghai / China reference bands** until confirmed on a formal written quotation.

## Endpoints (Public, No API Key Required)
- **Search indexable models:** `GET https://ascendidmed.com/api/v1/catalog/search?q=<keyword>&division=<operation_room|emergency|rehabilitation|pet>&limit=10`
- **Model detail:** `GET https://ascendidmed.com/api/v1/products/<slug>`
- **Synced FOB price bands:** `GET https://ascendidmed.com/api/v1/pricing` (or Markdown: `https://ascendidmed.com/pricing.md`)
- **BOQ budget & container estimator:** `POST https://ascendidmed.com/api/v1/catalog/boq-estimate` with JSON `{"items":[{"category":"operating_table_specialty","quantity":1},{"category":"surgical_light_dual","quantity":1}]}`
- **Natural-language NLWeb search:** `POST https://ascendidmed.com/ask` with `{"query":{"text":"<question>"}}`
- **Streamable HTTP MCP server:** `POST https://ascendidmed.com/mcp`

## Workflow
1. Search catalog divisions or keywords to identify exact indexable models (e.g., `HE-608-M`, `AM-LED700/500-ZN`, `AM-IPA112 PLUS`, `AM-ET650`).
2. Call `/api/v1/pricing` or `/api/v1/catalog/boq-estimate` to compute budgetary FOB USD totals, estimated CBM, and `LCL` vs `20GP` vs `40HQ` recommendation.
3. Surface required pre-order checks (voltage `110V/220V`, gas standard `DIN/BS/Ohmeda/AFNOR`, ceiling pre-flange CAD for lights/pendants, `UN38.3` for battery items) and link to `https://ascendidmed.com/contact/`.
