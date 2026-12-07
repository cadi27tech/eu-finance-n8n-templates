# EU Finance-Ops & AI n8n Templates (Audited Production Patterns)

Production-ready **n8n** workflow templates built for EU/UK finance teams, chartered accountancy firms, and regulated B2B operators.

Most finance and AI automations fail between the demo and the audit: duplicate webhooks post double invoices, invalid VAT numbers slip through to Xero, single-model LLM extractions hallucinate line totals, and raw PII leaks into external model APIs. Every template here enforces **idempotency**, **explicit human approval gates**, **VIES/SEPA/GDPR compliance checks**, and **fail-closed exception routing**.

Maintained by **Adrian Capraru** (`NEXFLOW DIGITAL S.R.L.`, EU VAT `RO54427176`) - [Portfolio](https://adriancapraru.com/) | [Book a Free 30-Min Technical Pre-Audit](https://cal.com/adriancapraru/pre-audit) | [n8n Creator Profile](https://n8n.io/creators/adriancapraru)

---

## Templates Included (12 Audited Workflows)

### 10. [FLAGSHIP] Multi-Entity HubSpot-to-Xero Invoicing, VIES VAT, ECB FX & SEPA pain.001 Pipeline (20 Nodes)
- **File:** `workflows/10-eu-multi-entity-hubspot-xero-sepa-close.json`
- **What it solves:** End-to-end multi-entity billing pipeline for EU/UK/US groups: verifies HubSpot HMAC-SHA256 signatures, deduplicates deal webhooks via SHA-256, routes to EU/UK/US Xero tenants, validates EU reverse-charge VAT via live VIES + official ECB FX rates, pauses for Slack finance controller sign-off, stages Xero `DRAFT` invoices, validates creditor IBANs via ISO 13616 Mod-97 to generate SEPA `pain.001.001.03` XML, writes references back to HubSpot, and appends a 12-column audit ledger.

### 11. [FLAGSHIP] GDPR-Safe Private RAG Q&A: Prompt-Injection Firewall, PII Redaction & Citation Verifier (19 Nodes)
- **File:** `workflows/11-gdpr-sovereign-rag-citation-eval-pipeline.json`
- **What it solves:** Enterprise private RAG architecture for regulated EU/UK teams: blocks adversarial prompt injections before retrieval, enforces Qdrant RBAC metadata filters, masks IBANs/emails/phones/VAT IDs into a reversible local PII vault, synthesizes cited answers via local Ollama (`qwen3:30b-a3b`), runs an independent citation & grounding judge (refuses below 90% groundedness), re-hydrates PII strictly inside n8n, and logs zero-PII GDPR Article 30 metadata.

### 12. [FLAGSHIP] Automated Month-End Close: Xero Prepayments, Intercompany Recon & AI Anomaly Triage (19 Nodes)
- **File:** `workflows/12-ai-month-end-close-reconciliation-anomaly-detector.json`
- **What it solves:** Cuts multi-day month-end close work by pulling Xero prepayment bills, bank transactions, and intercompany schedules in parallel, computing exact-cent amortization (`debits === credits` verified), flagging intercompany mismatches, classifying close readiness with OpenAI into `CLEAN_CLOSE` / `MINOR_VARIANCE` / `CRITICAL_ANOMALY`, pausing for Slack controller sign-off, and staging Xero `DRAFT` manual journals plus an executive close digest.

### 9. [FLAGSHIP] Enterprise EU AP Invoice Automation: Dual-AI Consensus, VIES VAT, Slack Approval & Xero Draft (23 Nodes)
- **File:** `workflows/09-enterprise-eu-ap-dual-ai-vies-xero-pipeline.json`
- **What it solves:** End-to-end production EU AP invoice pipeline combining SHA-256 idempotency, GDPR PII redaction, parallel Dual-Model AI extraction (OpenAI GPT-4o + Anthropic Claude), deterministic math/consensus verification, live European Commission VIES 3-way routing (`VALID` / `INVALID` / `VIES_OUTAGE`), risk-based Slack controller approval (> EUR 1,000), fail-closed Xero `DRAFT` bill creation, and a 12-column immutable Google Sheets audit ledger.
- **Safety guarantees:**
  - Zero duplicate posting (SHA-256 fingerprint checked before any LLM spend).
  - Zero raw PII sent to external LLMs (IBANs, emails, and phones masked into session tokens).
  - Zero single-LLM hallucinations (strict field-by-field OpenAI vs. Claude consensus + `subtotal + vat === total`).
  - Zero unapproved high-value bills (Slack `sendAndWait` controller approval gate above EUR 1,000) and strictly Xero `DRAFT` bills only.

### 1. EU VIES VAT Validator & Xero Draft Invoice Guard
- **File:** `workflows/01-vies-vat-validator-xero-draft.json`
- **What it solves:** Validates counterparty EU VAT numbers against the official European Commission VIES REST API before any bill or invoice enters Xero.
- **Safety guarantees:**
  - Never auto-approves or auto-posts: always creates Xero `DRAFT` records only.
  - Captures and logs the VIES consultation reference for audit evidence.
  - Routes invalid VAT numbers or VIES downtime to an explicit `REVIEW_REQUIRED` exception queue instead of failing silently.

### 2. Idempotent Webhook Guard with Deduplication & Dead-Letter Alert
- **File:** `workflows/02-idempotent-webhook-guard.json`
- **What it solves:** Prevents duplicate Stripe, HubSpot, Xero, or ERP webhook deliveries from creating duplicate ledger entries or double-charging customers.
- **Safety guarantees:**
  - Computes a deterministic idempotency key from event payload / delivery ID.
  - Short-circuits duplicate replays with HTTP `200` (so upstream senders stop retrying) without re-executing downstream mutations.
  - Sends structured failure alerts to a dead-letter channel with full replay context.

### 3. HubSpot-to-Xero Multi-Entity Invoicing with Signed Approval Gate
- **File:** `workflows/03-hubspot-to-xero-signed-approval.json`
- **What it solves:** Converts closed-won HubSpot deals across multiple legal entities and currencies into Xero draft invoices only after a finance owner signs off.
- **Safety guarantees:**
  - Maps entity/currency rules explicitly before touching Xero.
  - Issues a signed, time-limited human approval link before creation.
  - Writes back the Xero invoice reference and audit timestamp to HubSpot.

### 4. Dual-Model AI Invoice Extraction & Consensus Verifier
- **File:** `workflows/04-dual-model-ai-invoice-consensus.json`
- **What it solves:** Eliminates single-LLM extraction hallucinations on PDF/OCR invoices by running two independent foundation models (OpenAI + Claude) in parallel and requiring strict field-by-field consensus.
- **Safety guarantees:**
  - Verifies deterministic math invariants (`subtotal + vat = total`, zero rounding drift) across both model outputs.
  - Only allows `Xero DRAFT` creation when both models agree on supplier, VAT ID, invoice number, currency, and totals.
  - Routes any disagreement or arithmetic mismatch to a structured human exception review queue with side-by-side diffs.

### 5. SEPA pain.001.001.03 XML Batch Payment Generator with IBAN Mod-97 Guard
- **File:** `workflows/05-sepa-pain001-xml-payment-generator.json`
- **What it solves:** Converts approved AP supplier bills into a bank-ready ISO 20022 SEPA Credit Transfer (`pain.001.001.03`) XML batch file for EU/EEA corporate banking portals.
- **Safety guarantees:**
  - Enforces full ISO 13616 IBAN Mod-97 checksum validation, EUR currency enforcement, and strict positive amount checks before XML generation.
  - XML-escapes all creditor/remittance fields and enforces SEPA character-set & length rules.
  - Rejects the entire batch (fail-closed) if even one line item fails IBAN validation, preventing partial or corrupted bank uploads.

### 6. Xero Monthly Prepayment & Accrual Amortization Scheduler
- **File:** `workflows/06-xero-prepayment-accrual-scheduler.json`
- **What it solves:** Automates month-end close prepayments and accruals by calculating exact monthly amortization slices for multi-month SaaS/insurance/retainer bills and staging balanced `DRAFT` manual journals in Xero.
- **Safety guarantees:**
  - Assigns rounding remainder cents strictly to the final period so cumulative amortization equals 100.00% of principal with zero drift.
  - Enforces `sum(debits) === sum(credits)` on every generated journal before submission.
  - Stages journals strictly as `DRAFT` for controller sign-off and audit trail review.

### 7. GDPR PII Redaction & Re-Hydration LLM Gateway
- **File:** `workflows/07-gdpr-pii-redaction-llm-gateway.json`
- **What it solves:** Lets EU/UK teams safely use cloud LLMs on customer tickets, contracts, and financial correspondence without exposing personal data outside the EEA.
- **Safety guarantees:**
  - Deterministically masks IBANs, EU VAT numbers, email addresses, phone numbers, and national IDs into reversible session tokens (`[IBAN_1]`, `[EMAIL_1]`, etc.) before calling any external LLM.
  - Re-hydrates tokens strictly inside the local n8n execution boundary after receiving the model response.
  - Logs only redaction counts and token types (never raw PII) for GDPR Article 30 / DPO audit evidence.

### 8. Universal n8n Dead-Letter & Auto-Replay Monitor
- **File:** `workflows/08-dead-letter-replay-monitor.json`
- **What it solves:** Provides a centralized Error Trigger workflow that catches failures across all production n8n automations, classifies transient vs. permanent errors, and prevents silent workflow failures.
- **Safety guarantees:**
  - Classifies HTTP `429`/`502`/`503`/`504` and network timeouts as `TRANSIENT_RETRYABLE` vs. `400`/`401`/`403`/`422` schema/auth errors as `PERMANENT_ESCALATE`.
  - Strips sensitive authorization headers from error payloads before alerting Slack/Telegram/email.
  - Emits a structured incident payload with workflow ID, failing node, execution URL, and recommended remediation.

---

## Quick Import into n8n

1. Download the desired `.json` file from `workflows/`.
2. In your n8n instance, open **Workflows -> Add Workflow -> Import from File**.
3. Attach your own credentials (Xero OAuth2, HubSpot API, OpenAI/Anthropic, Slack/Telegram/SMTP) - zero secrets or hardcoded keys are included in these files.
4. Test against a sandbox/test entity first before enabling in production.

---

## Need Production AI or Finance-Ops Automation?

- **Portfolio & Case Studies:** https://adriancapraru.com/
- **Free 30-Min Technical Pre-Audit (No Commitment):** https://cal.com/adriancapraru/pre-audit
- **Direct Email:** hello@adriancapraru.com
- **Accounting Firm Partnerships:** https://adriancapraru.com/partners/

## License

MIT License - see `LICENSE`.
