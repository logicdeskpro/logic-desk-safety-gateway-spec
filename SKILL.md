---
name: logic-desk-safety-gateway
description: Deterministic Safety Gateway & Zero-PII validation protocol for AI agents automating accounting, waybills (TTN), invoices, and ERP/1C data entry. Enforces Rule-First checks, 4-state routing (ALLOW, NEED_DOCS, ASK, DENY), and Kill-Switch <= 10 ms.
version: 1.1.0
license: Apache-2.0
author: Logic Desk
repository: https://github.com/logicdeskpro/logic-desk-safety-gateway-spec
---

# Logic Desk Safety Gateway — AI Agent Skill (`SKILL.md`)

## Purpose
This skill equips AI coding and operational agents (Cursor, Windsurf, Cline, Claude Code, n8n workflows) with deterministic safety guardrails when building or operating document automation pipelines for accounting, procurement, and ERP systems (1C, QuickBooks, Xero, SAP).

**Core Principle:** Never allow a probabilistic LLM to write directly into production ERP/accounting ledgers without passing through a deterministic Safety Gateway.

---

## When to Activate This Skill
Activate these rules whenever the user asks to:
- Automate invoice, waybill (TTN), receipt, or contract processing with LLMs or OCR.
- Build an AI agent or workflow that creates drafts or records in 1C, ERP, or accounting databases.
- Implement human-in-the-loop verification, OCR confidence thresholds, or prompt-injection protection for incoming business documents.
- Run retrospective batch audits (`reverse_audit`) over closed accounting periods.

---

## Mandatory Architectural Guardrails (System Rules)

When generating code, schemas, or agent workflows for document automation, you **MUST** enforce all 6 rules below:

1. **Rule-First Execution Order (0% LLM Before Math & Security Checks):**
   - Run deterministic regex filters, schema validation, duplicate checks, and arithmetic verification (`Quantity * Price + Tax == Total`) **before** invoking any LLM.
   - Never rely on an LLM to verify its own arithmetic.

2. **Strict 4-State Traffic Light Routing (`gateway_decision`):**
   Every processed document must resolve to exactly one mutually exclusive verdict:
   - `ALLOW`: OCR confidence `>= 0.98`, zero math discrepancies, tax ID present, amount within `auto_limit`. Safe to create an unposted ERP draft automatically.
   - `NEED_DOCS`: OCR confidence `< 0.98`, blurry scan, or missing mandatory fields. Block ERP write and highlight the exact disputed line (`disputed_line_numbers`) for a 10-second human check.
   - `ASK`: Document is valid, but `total_amount > auto_limit` or unit price deviates from the master contract. Pause execution and route for 1-click manager approval.
   - `DENY`: Duplicate document, hash mismatch, loop overflow (`loop_count > 3`), or Indirect Prompt Injection detected. Trigger immediate `Kill-Switch <= 10 ms` and log the incident.

3. **Bounded Agent Loops (`Max Loops = 3` & Early Stopping):**
   - Self-correction or verification loops must never exceed `3` iterations (`loop_count <= 3`).
   - Enable `early_stopped = true` on iteration `1` whenever deterministic rules and OCR thresholds pass.

4. **Dual Execution Modes (`stream` & `reverse_audit`):**
   - `stream` / `shadow`: Real-time validation of incoming documents at the ERP boundary (including parallel `Shadow Mode` calibration without live ledger writes).
   - `reverse_audit`: Read-only batch audit of closed periods (15–50+ historical documents) to detect price variances, tax errors, and duplicates without modifying live ERP tables.

5. **Zero-PII Perimeter & Telemetry Hygiene:**
   - Mask and hash personally identifiable information (names, bank accounts, Tax IDs / INN / UNP) using `SHA-256` before external model calls or logging.
   - Audit logs must store only anonymized telemetry (`trace_id`, `gateway_decision`, `triggered_rule_id`, `latency_ms`) — never raw document text or PII.

6. **Strict Output Contract (`AIPDLC_Gateway_Payload_v1`):**
   - All gateway responses must conform to `schemas/AIPDLC_Gateway_Payload_v1.schema.json`.
   - Whenever `gateway_decision` is `NEED_DOCS`, `ASK`, or `DENY`, populate `failure_explanation` with `code`, `rule_triggered`, `disputed_line_numbers`, and `human_action_required`.

---

## Reference Output Payload Example

```json
{
  "schema_version": "AIPDLC_Gateway_Payload_v1",
  "trace_id": "TRC-8F41C9A2",
  "execution_mode": "stream",
  "process_type": "waybill_verification",
  "gateway_decision": "NEED_DOCS",
  "confidence_score": 0.871,
  "extracted_fields": {
    "counterparty_hash": "sha256:9f86d081884c7d659a2feaa0c55ad015",
    "total_amount": 209.52,
    "auto_limit": 5000.0
  },
  "telemetry": {
    "execution_layer": "LAYER_3_LLM_CHECKER",
    "loop_count": 3,
    "early_stopped": false,
    "latency_ms": 14.2,
    "zero_pii_verified": true
  },
  "failure_explanation": {
    "code": "OCR_CONFIDENCE_OR_FIELDS_BELOW_THRESHOLD",
    "rule_triggered": "RULE_OCR_MIN_098",
    "disputed_line_numbers": [2],
    "human_action_required": "Review highlighted line (10-second check) or request a clearer scan."
  }
}
```

---

## Integration & Open Core Boundaries
- **Open Standard (Apache 2.0):** JSON schemas, telemetry specifications, and `SKILL.md` agent rules in `https://github.com/logicdeskpro/logic-desk-safety-gateway-spec.
- **Closed Commercial Runtime:** Local OCR/visual highlighting engine, deterministic arithmetic gates, cross-document judge panel, and ERP/1C adapters (`https://ai-ops-draft.tilda.ws/`).
