Logic Desk Safety Gateway Specification (AI-PDLC Open Core Standard)



Logic Desk Safety Gateway is a deterministic verification and security middleware architecture designed to sit between Large Language Models (LLMs / OCR pipelines) and mission-critical enterprise accounting or ERP systems (1C, SAP, QuickBooks, Xero, Bitrix24).
This repository provides the Open Core public specification: the machine-readable JSON Schema contract (AIPDLC_Gateway_Payload_v1), architectural guardrails, and anonymized payload examples (Zero-PII). (The proprietary runtime engine, deterministic rule compiler, and custom OCR adapters remain closed-source).

## 1. Why LLMs Cannot Write Directly to Accounting & ERP Systems

Deploying raw LLMs or autonomous agents directly onto primary financial documents (invoices, waybills, acts, customs declarations) introduces four fatal production risks:
1. Silent Hallucinations: Misread digits, swapped tax rates, or fabricated SKUs written directly into ledger drafts.
2. Indirect Prompt Injection: Malicious instructions hidden inside incoming vendor PDFs or invoices hijacking agent behavior.
3. Unbounded Verification Loops: Naive Maker ↔ Checker agent loops burning tokens and latency without converging.
4. PII & Regulatory Leakage: Sensitive personal or corporate data (GDPR, 152-FZ, Belarus Law No. 99-Z) sent to external cloud APIs.

## 2. The 4-State Deterministic Traffic Light (gateway_decision)

Every document processed by the pipeline must pass deterministic validation before any ERP/1C write action is permitted. The Gateway enforces four strict, mutually exclusive routing states:

Decision State	Trigger Condition	System Action	Human Effort
ALLOW
	confidence_score >= 0.98, 0 math discrepancies, exact SKU/tax match, and all policy limits passed.	Auto-creates a verified draft entry in 1C / ERP / QuickBooks.	0 sec (Fully automated)
NEED_DOCS
	Missing mandatory fields, unreadable/blurry scan (confidence_score < 0.98), or missing supporting contract/waybill.	Blocks ERP write; highlights the exact disputed line item for rapid review or requests missing pages.	~10 sec (Single-line highlight check)
ASK
	Valid document structure, but business threshold exceeded (e.g., invoice amount > limit, unknown vendor, price variance).	Pauses execution and routes an approval request with an explainable diff to the responsible manager/accountant.	1-click approval / rejection
DENY
	Prompt injection detected, forbidden operation, tampered document hash, or compliance violation (Zero-PII / sanctions).	Hard block (Kill-Switch <= 10 ms), security alert logged via trace_id, zero ERP interaction.	Blocked automatically


## 3. Four Core Engineering Principles

To guarantee deterministic reliability and low latency on local or hybrid infrastructure, the specification enforces four architectural rules:
1. Rule-First (Deterministic-First Filtering): Never invoke an LLM where deterministic code succeeds. Regex masks, tax/VAT arithmetic cross-checks, date logic, and hard limits execute at Layer 1 (0% LLM) before any neural inference.
2. Two-Stage Catalog Matching (BM25 + Semantic): Line-item reconciliation against ERP nomenclature runs lexical exact/BM25 matching on SKUs and tax IDs first, falling back to dense semantic embeddings only for unstructured vendor descriptions.
3. Early Stopping in Verification Loops (loop_count <= 3): Multi-agent Maker ↔ Checker validation enforces a hard cap of 3 iterations and terminates immediately on iteration 1 (Early Stopping) once confidence_score >= 0.98 and deterministic math checks pass.
4. Explainable Failures (failure_explanation): Any non-ALLOW decision (NEED_DOCS, ASK, DENY) must emit a structured, machine-readable reason code, triggered rule ID, and explicit human remediation step—never a silent failure.

## 4. Zero-PII & Hardware Kill-Switch Guarantees

• Zero-PII Telemetry: All audit logs (Gateway_Telemetry_Log_v1) strip personal names, passport numbers, bank accounts, and raw document payloads, retaining only anonymized cryptographic hashes and trace_id correlation keys.
• 10-Day Shadow Mode: Production rollouts begin in read-only draft calibration mode alongside existing staff workflows before enabling automated ledger posting.
• Kill-Switch (<= 10 ms): Instant circuit breaker isolating the AI gateway from ERP APIs upon anomaly detection.

## 5. Repository Structure

```text
logic-desk-safety-gateway-spec/
├── SKILL.md                                      # AI Agent Skill definition (Cursor, Claude Code, Windsurf, Codex)
├── index.html                                    # Interactive Traffic Light Simulator (GitHub Pages)
├── schemas/
│   └── AIPDLC_Gateway_Payload_v1.schema.json     # Strict JSON Schema contract
├── examples/
│   ├── 01_allow_invoice.json                     # Green: Auto-draft (>= 98% OCR)
│   ├── 02_need_docs_blurry_scan.json             # Yellow: 10s line highlight (< 98% OCR)
│   ├── 03_ask_limit_exceeded.json                # Orange: 1-click manager approval
│   └── 04_deny_prompt_injection.json             # Red: Kill-Switch <= 10 ms block
├── LICENSE                                       # Apache 2.0
└── README.md
```

## 6. Production Audit Pack (Agensi.io — $24)

Need ready-to-use deterministic discrepancy matrices (VAT/tax rate checks, composite SHA-256 duplicate rules, sequence gap validators, and pre-tuned client_profile.yaml templates for 1C, QuickBooks, and Xero)?
• Get the full pack: Logic Desk Reverse Shadow Audit Pack v1.0 ($24) on Agensi.io
https://www.agensi.io/skills/logic-desk-reverse-shadow-audit-pack?utm_source=github&utm_medium=readme&utm_campaign=audit_pack
• Get the Email & Inbox Triage Guardrail Pack ($24) on Agensi.io: https://www.agensi.io/skills/logic-desk-enterprise-email-ticket-triage-guardrail-pack?utm_source=github&utm_medium=readme&utm_campaign=email_triage_pack) 


## 7. Deployment & Contact

- **AI Agent Skill (`SKILL.md`):** Drop `SKILL.md` (along with `schemas/` and `examples/`) into your project root so Cursor, Windsurf, Cline, or Claude Code automatically enforce the 4-state Safety Gateway contract.
- **Live Interactive Simulator (Zero-PII):** https://logicdeskpro.github.io/logic-desk-safety-gateway-spec/
- **Live Overview & Pilot Architecture:** https://ai-ops-draft.tilda.ws (RU) | https://ai-ops-draft.tilda.ws/en (EN)
- **Async Benchmark Test:** Validate accuracy on 10–15 anonymized documents within 24 hours via Telegram: `@logic_desk_team`



