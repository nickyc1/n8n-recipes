# Recipe: Webhook lead enrichment and routing

A lead form submission comes in, gets enriched with company and person data, scored by an LLM, and routed to either Slack (for hot leads) or your CRM (for everyone else).

## What it does

1. Webhook receives a form submission with `email`, `name`, `company`
2. Hunter/RocketReach enrichment pulls company size, industry, founder LinkedIn
3. LLM node scores the lead: hot / warm / cold (structured output)
4. IF hot → post to #sales-hot-leads in Slack
5. ELSE → write the enriched lead to your CRM (HubSpot, Salesforce, Attio, etc.)
6. Log every lead to a Google Sheet for backup

## Why this exists

The standard "form → CRM → notify SDR" pattern misses two things:

1. **Enrichment.** Raw form fills don't tell you if this is a $50K deal or a tire-kicker.
2. **Triage.** A 5-second LLM scoring step can cut SDR noise by 80%.

This recipe puts both upstream of the CRM.

## Nodes

| # | Node | Type | Notes |
|---|---|---|---|
| 1 | Webhook | Trigger | Production URL, set as your form's submit endpoint |
| 2 | Set: normalize | Set | Lowercase email, strip whitespace, parse name |
| 3 | HTTP: Hunter or RocketReach | Action | Pull company + person data |
| 4 | Code: shape enriched item | Code | Combine form + enrichment into one object |
| 5 | Anthropic / OpenAI | LLM | Score with structured output: `{score: "hot"|"warm"|"cold", reasoning: string}` |
| 6 | IF: score == "hot" | Flow | Branch |
| 7a | Slack: Post Message | Action | Hot lead alert to sales channel |
| 7b | HTTP: CRM upsert | Action | Write to HubSpot/Salesforce/Attio |
| 8 | Google Sheets: Append | Action | Backup log of every lead |

## The LLM prompt

```
You are a B2B SDR scoring a new lead for our company.

Our ICP: [your ICP description — e.g., "B2B SaaS founders, $1M-$10M ARR,
running paid ads, no full-time marketer"]

Score the lead below. Return ONLY a JSON object with two fields:
- score: one of "hot", "warm", "cold"
- reasoning: one sentence

Lead data:
- Name: {{ $json.name }}
- Email: {{ $json.email }}
- Company: {{ $json.company }}
- Company size: {{ $json.company_size }}
- Industry: {{ $json.industry }}
- Title: {{ $json.title }}

Definitions:
- hot: matches our ICP exactly, decision-maker, signs of buying intent
- warm: partial ICP match, may be evaluator not buyer
- cold: not ICP, or unclear, or competitor
```

Pin the model (e.g., `claude-haiku-4` for cost) and set structured output to enforce the JSON shape.

## Credentials needed

- A people-data API (Hunter, RocketReach, Clearbit, or Apollo)
- An LLM API key (Anthropic or OpenAI)
- CRM API credential
- Slack OAuth

## Error handling

- Pattern 1 (Error Trigger) → log to #ops-alerts
- Pattern 2 (Continue On Fail) on the enrichment API — fall back to the raw form data with `enriched: false` flag if enrichment errors
- Pattern 3 (retry) on the CRM call

## Anti-patterns to avoid

- **Don't let the LLM write to the CRM directly.** Always branch on the score in n8n flow control, not inside the LLM prompt. LLMs hallucinate.
- **Don't skip the backup sheet.** Every lead should land in a sheet even if the CRM call fails. That sheet is your recovery point.
- **Don't auto-route to a sales rep.** Send to a channel where reps self-claim. Auto-assignment creates blame loops.

## How to verify it's running

- Submit a test form. Check Slack within 5 seconds for the hot/warm/cold line.
- Check the CRM for the new record (warm/cold path).
- Check the backup sheet for the row.
