# Lead Enrichment Pipeline — n8n + Groq + Google Sheets

![n8n](https://img.shields.io/badge/n8n-workflow-orange?logo=n8n)
![Groq](https://img.shields.io/badge/Groq-llama--3.3--70b-blue)
![Google Sheets](https://img.shields.io/badge/Google%20Sheets-integrated-brightgreen?logo=google-sheets)
![Webhook](https://img.shields.io/badge/trigger-webhook-purple)
![License](https://img.shields.io/badge/license-MIT-green)

An AI-powered lead enrichment API built on n8n. Send a basic contact (`name`, `company`, `email`) via webhook and receive back a fully enriched lead profile — industry, company size, decision-maker score, pain points, outreach tips, and budget estimate — all saved automatically to Google Sheets.

---

## Use Case

Built for:
- **Sales teams** who need instant intelligence before calling a prospect
- **CRM systems** that capture leads from forms or chatbots
- **Agencies** running outreach campaigns that need hyper-personalization
- **SaaS companies** enriching trial signups for SDR prioritization

Integrates with any system via webhook — Typeform, Webflow, HubSpot, Zapier, custom code, etc.

---

## Architecture

```
POST /webhook/lead-enrichment
  { name, company, email, title? }
         │
         ▼
   Validate Input
   (check required fields)
         │
         ▼
   Groq AI Enrich Lead
   (llama-3.3-70b-versatile)
   Returns:
   ├─ industry
   ├─ company_size
   ├─ company_description
   ├─ decision_maker_likelihood (0-10)
   ├─ pain_points[]
   ├─ outreach_tips[]
   ├─ budget_range_estimate
   └─ enrichment_confidence
         │
         ▼
   Merge & Score Lead
   (calculates composite lead_score)
         │
         ├──► Google Sheets Append
         │    (saves all enriched fields)
         │
         └──► Respond to Webhook
              (returns enriched JSON)
```

---

## Nodes

| # | Node | Type | Purpose |
|---|------|------|---------|
| 1 | Webhook: Receive Lead | `n8n-nodes-base.webhook` | Accepts POST requests |
| 2 | Validate Input | `n8n-nodes-base.code` | Validates required fields |
| 3 | Groq AI Enrich Lead | `n8n-nodes-base.httpRequest` | Calls Groq for enrichment |
| 4 | Merge & Score Lead | `n8n-nodes-base.code` | Computes composite lead score |
| 5 | Google Sheets Append | `n8n-nodes-base.googleSheets` | Persists enriched lead |
| 6 | Respond to Webhook | `n8n-nodes-base.respondToWebhook` | Returns JSON response |

---

## Setup Guide

### 1. Prerequisites
- [n8n](https://n8n.io) (cloud or self-hosted)
- Google Cloud project with Sheets API enabled
- Groq API key → [console.groq.com](https://console.groq.com)

### 2. Configure Credentials

#### Google Sheets OAuth2
1. Go to [Google Cloud Console](https://console.cloud.google.com) → Enable **Google Sheets API**
2. Create OAuth 2.0 credentials (Desktop/Web)
3. In n8n → Settings → Credentials → **Google Sheets OAuth2 API** → authenticate

#### Groq API Key
1. Get your key at [console.groq.com/keys](https://console.groq.com/keys)
2. In n8n → Settings → Credentials → **HTTP Header Auth**
   - Header Name: `Authorization`
   - Header Value: `Bearer gsk_YOUR_KEY_HERE`

### 3. Prepare Google Sheet
Create a Google Sheet named **"Leads"** with these column headers in row 1:

```
Name | Company | Email | Title | Industry | Company Size | Company Description | Lead Score | Decision Maker Likelihood | Pain Points | Outreach Tips | Budget Estimate | Best Contact Time | Enriched At | Confidence
```

Copy the Sheet ID from the URL:  
`https://docs.google.com/spreadsheets/d/**SHEET_ID_HERE**/edit`

Paste it into the **Google Sheets Append** node → Document ID field.

### 4. Import & Activate
1. n8n → Workflows → Import from File → `workflow.json`
2. Assign credentials to nodes 3, 5
3. Update the Google Sheet ID in node 5
4. **Activate** the workflow
5. Copy the webhook URL from node 1

---

## API Usage

### Endpoint
```
POST https://your-n8n-domain/webhook/lead-enrichment
Content-Type: application/json
```

### Request Body
```json
{
  "name": "Alice Johnson",
  "company": "Acme Corp",
  "email": "alice@acmecorp.com",
  "title": "Head of Operations"
}
```

### Response
```json
{
  "success": true,
  "lead": {
    "name": "Alice Johnson",
    "company": "Acme Corp",
    "email": "alice@acmecorp.com",
    "lead_score": 78,
    "industry": "Manufacturing",
    "company_size": "201-1000",
    "decision_maker_likelihood": 8,
    "budget_range_estimate": "$1000-$5000/mo",
    "enrichment_confidence": 0.85,
    "enriched_at": "2026-06-30T08:15:00.000Z"
  }
}
```

---

## Lead Scoring Formula

The composite `lead_score` (0–100) is calculated as:
- **50%** — Decision maker likelihood (0-10 scale → 0-50 pts)
- **30%** — AI enrichment confidence (0-1 → 0-30 pts)
- **20%** — Company size (enterprise/mid-market = 20, SMB = 10)

---

## Author

Built by **Dilovar Sam** — AI Automation Freelancer  
n8n cloud: [dsam.app.n8n.cloud](https://dsam.app.n8n.cloud)

---

## License

MIT
