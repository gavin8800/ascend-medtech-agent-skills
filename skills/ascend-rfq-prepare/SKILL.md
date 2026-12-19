---
name: ascend-rfq-prepare
description: Gather required BOQ specifications (models, quantities, destination country, voltage, gas standard, certificates) and prepare a clean quotation request for Shanghai Ascend Medtech's Shanghai desk.
---

# Ascend Medtech RFQ Preparation Guide

Use this skill when a user wants to request a formal quotation or upload a hospital / veterinary BOQ to Shanghai Ascend Medtech Co., Ltd.

## Never Auto-Submit Without User Confirmation
Always ask the user to confirm their work email, organization, destination country, and item list before submitting an inquiry to `POST https://ascendidmed.com/wp-json/ascend/v1/inquiry` or clicking submit on `#a2-form`.

## Required & Recommended RFQ Details
- **Required:** Buyer work email (`email`)
- **Recommended for 1-Business-Day Quote:**
  - Equipment models or room list + quantities (`message` or attached Excel/PDF/CSV/image BOQ via `boq`)
  - Organization / hospital / distributor name (`company`)
  - Destination country (`country`) — determines voltage (`110V/220V`), plug, and medical gas standard (`DIN`, `BS`, `Ohmeda/NFPA`, `AFNOR`)
  - Required regulatory pack (e.g., legal-manufacturer CE/ISO 13485, Free Sale Certificate, UN38.3)

## Direct Channels
- **Web BOQ Upload Desk:** `https://ascendidmed.com/contact/`
- **Email:** `hi@ascendidmed.com`
- **WhatsApp:** `+86 139 1547 2377` (`https://wa.me/8613915472377`)
- **Response SLA:** Line-by-line matched specification and FOB China quotation within 1 business day (Mon-Fri 09:00-18:00 UTC+8).
