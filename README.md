# EU Finance-Ops n8n Templates (Audited Production Patterns)

Production-ready **n8n** workflow templates built for EU/UK finance teams, chartered accountancy firms, and regulated B2B operators.

Most finance automations fail between the demo and the audit: duplicate webhooks post double invoices, invalid VAT numbers slip through to Xero, and unapproved AI drafts hit the ledger. Every template here enforces **idempotency**, **explicit human approval gates**, **VIES/EU compliance checks**, and **fail-closed exception routing**.

Maintained by **Adrian Capraru** (`NEXFLOW DIGITAL S.R.L.`, EU VAT `RO54427176`) - [Portfolio](https://adriancapraru.com/) | [Book a Free 30-Min Technical Pre-Audit](https://cal.com/adriancapraru/pre-audit) | [n8n Creator Profile](https://n8n.io/creators/adriancapraru)

---

## Templates Included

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

---

## Quick Import into n8n

1. Download the desired `.json` file from `workflows/`.
2. In your n8n instance, open **Workflows -> Add Workflow -> Import from File**.
3. Attach your own credentials (Xero OAuth2, HubSpot API, Slack/Telegram/SMTP) - zero secrets or hardcoded keys are included in these files.
4. Test against a sandbox/test entity first before enabling in production.

---

## Need Production AI or Finance-Ops Automation?

- **Portfolio & Case Studies:** https://adriancapraru.com/
- **Free 30-Min Technical Pre-Audit (No Commitment):** https://cal.com/adriancapraru/pre-audit
- **Direct Email:** hello@adriancapraru.com
- **Accounting Firm Partnerships:** https://adriancapraru.com/partners/

## License

MIT License - see `LICENSE`.
