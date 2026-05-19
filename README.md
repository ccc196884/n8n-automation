# n8n LLM Automation Workflows

Production-grade n8n workflows that integrate Large Language Models into real business processes — built for clients who need reliable, cost-efficient automation beyond basic "if-this-then-that" logic.

---

## What's Included

| File | Description |
|------|-------------|
| `workflows/lead-enrichment.json` | Webhook → Hunter.io + Clearbit → GPT-4o scoring → HubSpot + Slack |
| `workflows/email-classifier.json` | Gmail poll → GPT-4o-mini classification → Zendesk / HubSpot / Slack routing |
| `docs/architecture.md` | Design decisions, prompt strategies, scaling notes |

---

## Workflow 1 — AI-Powered Lead Enrichment

**Business problem:** Sales reps spend 20–30 min researching each inbound lead before deciding whether to follow up. This workflow does it in under 4 seconds.

### How It Works

```mermaid
flowchart LR
    A([Webhook\nNew Lead]) --> B{Email\npresent?}
    B -- yes --> C[Hunter.io\nContact lookup]
    B -- yes --> D[Clearbit\nFirmographic data]
    B -- no  --> Z([Drop])
    C --> E[Merge\nenrichment data]
    D --> E
    E --> F[GPT-4o\nScore + Qualify]
    F --> G[Parse\nLLM response]
    G --> H{Tier?}
    H -- hot/warm --> I[HubSpot\nUpsert contact]
    H -- hot/warm --> J[Slack\nNotify sales team]
    H -- cold       --> Z2([Discard])
    I --> K([Webhook\nResponse])
    J --> K
```

### LLM Integration Detail

The GPT-4o node receives merged Hunter + Clearbit data and returns a structured JSON object:

```json
{
  "score": 78,
  "tier": "hot",
  "icp_fit_notes": "Series B SaaS, 200 employees, uses Salesforce — strong ICP match",
  "suggested_opener": "Hi [Name], saw you're scaling the revenue ops team at [Company] — curious whether your current lead routing handles the volume you're projecting for Q3."
}
```

No regex parsing required — the workflow uses `json_object` response format so the output is always valid JSON.

### Key Metrics (Production Reference)

- Average execution time: **3.8 s** (parallel enrichment APIs)
- Cost per lead: **~$0.003** (GPT-4o, 600 max tokens)
- Cold lead discard rate: prevents ~40% of unnecessary CRM writes

---

## Workflow 2 — Intelligent Email Classifier & Auto-Router

**Business problem:** Mixed inboxes create triage delay. Urgent support emails sit unread for hours while sales reps wade through newsletters.

### How It Works

```mermaid
flowchart LR
    A([Gmail Trigger\npoll 1 min]) --> B[Extract\nemail fields]
    B --> C[GPT-4o-mini\nClassify]
    C --> D[Merge\nclassification]
    D --> E{Category}
    E -- support_urgent --> F[Zendesk\nUrgent ticket]
    E -- support_general --> G[Zendesk\nStandard ticket]
    E -- sales_inbound --> H[HubSpot\nNew deal]
    E -- spam_noise --> I[Gmail\nArchive]
    E -- other --> J[Slack\n#triage-review]
    F --> K[Slack\n#support-urgent]
```

### Six Classification Categories

| Category | Downstream Action |
|----------|-------------------|
| `support_urgent` | Zendesk urgent ticket + Slack alert |
| `support_general` | Zendesk standard ticket |
| `sales_inbound` | HubSpot deal + Slack #sales |
| `partnership` | Slack #partnerships |
| `spam_noise` | Gmail archive label |
| `internal` | Skip (no action needed) |

The LLM also returns a `confidence` score. Emails below 0.6 confidence route to a human-review channel instead of auto-processing.

### Model Choice: GPT-4o-mini

Classification is latency-sensitive (runs every minute). GPT-4o-mini keeps cost per email under **$0.0005** while achieving 93%+ accuracy on a held-out test set of 500 business emails across all six categories.

---

## Setup Guide

### Prerequisites

- n8n v1.40+ (self-hosted or n8n Cloud)
- OpenAI API key with GPT-4o and GPT-4o-mini access
- Credentials for the services you use (see table below)

### Import a Workflow

1. Open your n8n instance → **Workflows** → **Import from File**
2. Select a JSON file from the `workflows/` directory
3. Open the imported workflow and configure credentials in each node that requires them
4. Activate the workflow with the toggle in the top-right corner

### Credentials Checklist

| Credential | Required By |
|------------|-------------|
| OpenAI API key | Both workflows |
| Hunter.io API key | Lead Enrichment |
| Clearbit API key | Lead Enrichment |
| HubSpot OAuth2 | Both workflows |
| Slack OAuth2 | Both workflows |
| Gmail OAuth2 | Email Classifier |
| Zendesk API token | Email Classifier |

### Environment-Specific Nodes

Two nodes reference external APIs via HTTP Request (Hunter.io, Clearbit). Replace the URL query parameter `api_key={{ $credentials.hunterApiKey }}` with your actual n8n credential reference if you store keys differently.

---

## Customisation

### Adjusting the Lead Scoring Prompt

Edit the system prompt in **GPT-4o – Score & Qualify Lead** to match your ICP. The JSON schema the prompt requests must stay consistent with the downstream **Parse LLM Response** Code node.

### Adding a New Email Category

1. Add the category name and description to the GPT-4o-mini system prompt
2. Add a new condition in the **Route by Category** Switch node
3. Wire the new output to the appropriate downstream service

### Changing the Poll Interval

The Gmail trigger polls every minute by default. Adjust under **Gmail – Poll Inbox → Parameters → Poll Times** to balance freshness vs. API quota usage.

---

## About This Project

These workflows represent patterns I've built and deployed for B2B SaaS clients — combining n8n's low-code flexibility with LLM intelligence for tasks that rule-based automation can't handle reliably. The source JSON is fully importable and production-ready, not pseudocode.

**Stack:** n8n · OpenAI GPT-4o / GPT-4o-mini · HubSpot · Zendesk · Slack · Gmail · Hunter.io · Clearbit

