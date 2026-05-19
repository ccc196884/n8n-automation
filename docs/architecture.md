# Architecture Deep-Dive

This document explains the design decisions behind each workflow and how the LLM integration layer connects n8n's native nodes to AI inference.

---

## Shared Design Principles

| Principle | Implementation |
|-----------|---------------|
| **Fail-fast validation** | Input guard nodes run before any external API call, preventing unnecessary token spend |
| **LLM as a narrow specialist** | Each LLM node has a single, tightly-scoped task with a low temperature (0.1–0.3) |
| **Structured outputs** | All LLM nodes request `json_object` response format; a downstream Code node parses and validates the shape |
| **Idempotency** | CRM writes use upsert operations; re-running a workflow on the same input is safe |
| **No blocking waits** | Webhook workflows return immediately after the router step; downstream writes are fire-and-forget |

---

## Workflow 1 — Lead Enrichment Pipeline

### Data Flow

```
Incoming Webhook
      │
      ▼
┌─────────────────┐
│ Validate Email  │  ← Guard: reject if email missing
└────────┬────────┘
         │  (parallel)
    ┌────┴────┐
    ▼         ▼
Hunter.io  Clearbit    ← External enrichment APIs (async)
    │         │
    └────┬────┘
         ▼
   Merge Node          ← Combines both API responses into one item
         │
         ▼
  GPT-4o Scoring       ← Single LLM call: score + tier + opener
         │
         ▼
   Parse + Validate    ← JS: extract JSON, attach original email
         │
         ▼
 Hot/Warm Filter       ← IF node: drop cold leads before CRM write
         │
    ┌────┴────┐
    ▼         ▼
HubSpot    Slack       ← Parallel: CRM upsert + team notification
    │
    ▼
Webhook Response
```

### GPT-4o Prompt Strategy

The scoring prompt is designed to stay deterministic:
- Temperature 0.3 — low enough for consistent JSON, high enough to vary phrasing in openers
- Explicit JSON schema described in the system prompt reduces parsing failures
- `max_tokens: 600` caps cost per execution to ~$0.003 at current pricing

### Why Parallel Enrichment?

Hunter.io and Clearbit serve different data dimensions — contact metadata vs. firmographic profile. Running them in parallel via two branches into a Merge node cuts wall-clock latency roughly in half compared to sequential calls.

---

## Workflow 2 — Email Classifier & Auto-Router

### Data Flow

```
Gmail Trigger (poll every 1 min)
         │
         ▼
   Extract Fields      ← Code node: normalise fields, truncate body to 2000 chars
         │
         ▼
GPT-4o-mini Classify   ← Six-category classification + metadata extraction
         │
         ▼
  Merge + Validate     ← Attach classification back to email item
         │
         ▼
   Switch (Router)     ← Pattern-match on `category` string
    │   │   │   │
    ▼   ▼   ▼   ▼
 ZD-U ZD-S HS  Gmail  ← Zendesk urgent / Zendesk std / HubSpot deal / Archive
         │
    (Urgent path)
         ▼
  Slack #support-urgent
```

### Model Selection: GPT-4o-mini

Classification is a latency-sensitive task (runs every minute). GPT-4o-mini delivers:
- ~5× lower cost than GPT-4o for simple classification
- P99 latency under 2 seconds for payloads under 2 000 tokens
- Sufficient accuracy for 6-class email categorisation (internal benchmarks: 93%+ on held-out test set)

### Confidence Threshold Approach

The LLM returns a `confidence` float (0.0–1.0). At confidence < 0.6, the workflow falls through to the default "other" branch in the Switch node, which routes to a human-review Slack channel. This prevents mis-classifying edge-case emails.

### Token Budget

Body text is truncated to 2 000 characters before the LLM call. This keeps the per-email cost under $0.0005 while capturing enough signal for accurate classification of typical business emails.

---

## Credentials Required

| Service | n8n Credential Type | Used In |
|---------|---------------------|---------|
| OpenAI | `openAiApi` | Both workflows |
| Hunter.io | `httpQueryAuth` | Lead Enrichment |
| Clearbit | `httpHeaderAuth` | Lead Enrichment |
| HubSpot | `hubspotOAuth2Api` | Both workflows |
| Slack | `slackOAuth2Api` | Both workflows |
| Gmail | `gmailOAuth2` | Email Classifier |
| Zendesk | `zendeskApi` | Email Classifier |

---

## Scaling Considerations

- **Rate limits**: Hunter.io free tier allows 50 requests/month. For production, add a rate-limiter node before the enrichment branch or upgrade to a paid plan.
- **Queue mode**: Enable n8n queue mode (Bull + Redis) when processing >500 emails/day to prevent Gmail trigger overlap.
- **Error handling**: Attach an Error Trigger workflow to send a Slack alert on execution failure. Both workflows have `errorWorkflow: ""` as a placeholder — wire it to your error handler.
- **LLM fallback**: If OpenAI returns a 429 or 5xx, n8n's built-in retry with exponential back-off (set under *Workflow Settings → Retry on Fail*) handles transient failures without custom code.

