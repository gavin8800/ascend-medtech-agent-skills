---
name: ascend-compliance-check
description: Verify China medical device compliance expectations (legal-manufacturer CE/MDR, ISO 13485, IEC 60601, UN38.3 battery export docs, and Shanghai pre-shipment power-on QC) using Ascend Medtech's documentation portal.
---

# Ascend Medtech Compliance & Pre-Shipment QC Checklist

Use this skill when buyers ask how to verify Chinese medical device certificates before paying a deposit, what pre-shipment checks apply to hospital equipment, or how human vs. veterinary device rules differ.

## Sources (Public)
- **Docs MCP server:** `POST https://ascendidmed.com/mcp/docs` (tool: `get_ce_mdr_verification_checklist`, `search_buying_guides`)
- **Verification guide (Markdown):** `https://ascendidmed.com/verify-china-medical-device-ce-mdr-iso-13485-documents.md`
- **Sourcing workflow (Markdown):** `https://ascendidmed.com/how-we-source-medical-equipment.md`
- **Buying guides API:** `GET https://ascendidmed.com/api/v1/guides?q=CE+MDR`

## Mandatory Verification Steps Before Deposit
1. **Legal Manufacturer Match:** Certificate holder name matches the physical device nameplate and IFU (not a trading company name).
2. **Accreditation Lookup:** Verify the 4-digit Notified Body code in the European Commission NANDO database and ISO 13485 status via IAF CertSearch.
3. **Model Code Match:** Confirm the exact model code printed on the Commercial Invoice appears on the EU Declaration of Conformity / certificate annex.
4. **Site-Prep & Export Safety:** Confirm `110V/220V` voltage, `DIN/BS/Ohmeda/AFNOR` gas probes, ceiling pre-flange CAD (`45-60 days` pre-shipment), `UN38.3` + `MSDS` for lithium-battery equipment, and ISPM-15 wooden crates.
5. **Pre-Shipment Power-On QC:** Require serial-number photos and power-on test video (load/lift cycles, lux output, leak checks) **before releasing the 70% balance**.
6. **Human vs. Veterinary Boundary:** EU MDR `2017/745` applies strictly to human medical devices — never state it applies to veterinary equipment.
