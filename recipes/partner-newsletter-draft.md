# Recipe: Partner / customer newsletter draft

Manual trigger. Pulls partner or customer activity from the last 7 days, builds a section per partner, generates a draft newsletter in your voice via an LLM, opens it as a Notion page for editing.

## What it does

1. Manual trigger
2. Pulls partner activity from your sources (CRM, ad accounts, support tickets, etc.)
3. Groups events by partner
4. For each partner, the LLM writes a 1-paragraph blurb in your voice (using your voice-profile if you have one — see [`voice-profile-kit`](https://github.com/nickyc1/voice-profile-kit))
5. Assembles into a full newsletter draft
6. Creates a new Notion page with the draft for you to edit
7. Slack notification with the Notion link

## Why this exists

Partner / customer newsletters are one of the highest-leverage marketing pieces, and one of the most-skipped because they require synthesis. The synthesis is what an LLM can do once you give it the raw activity feed.

This recipe is the bridge.

## Nodes

| # | Node | Type | Notes |
|---|---|---|---|
| 1 | Manual Trigger | Trigger | Or schedule weekly |
| 2 | Set: date range | Set | Last 7 days |
| 3a | HTTP: CRM activity | Action | Deals advanced, demos booked, NPS responses |
| 3b | HTTP: ad performance | Action | Top-performing partner campaigns |
| 3c | HTTP: support / community | Action | Notable threads, issues, wins |
| 4 | Code: group by partner | Code | Bucket events by partner name |
| 5 | Anthropic / OpenAI | LLM | One call per partner. Voice-calibrated. |
| 6 | Code: assemble newsletter | Code | Combine intro + per-partner + closer |
| 7 | HTTP: Notion create page | Action | New page in the Newsletter Drafts database |
| 8 | Slack: notify | Action | "Newsletter draft ready: <Notion URL>" |

## The LLM prompt (per partner)

```
You are writing a one-paragraph blurb for our partner newsletter, in our
brand voice.

VOICE:
{{ paste your voice-profile.md quick reference card }}

PARTNER: {{ $json.partner_name }}

RAW ACTIVITY (last 7 days):
{{ $json.events }}

INSTRUCTIONS:
- One paragraph. Three to five sentences.
- Lead with the most interesting outcome from the activity.
- Include one specific number if available.
- End with one forward-looking line.
- Do not use em dashes. Do not use "the truth is..." or similar AI phrasing.
- If the activity is thin, write less rather than padding.

Return only the paragraph, no preamble.
```

## Newsletter structure

```
# [Title — set by editor]

[Intro paragraph: what's the through-line of the week]

## [Partner A]
[LLM-generated paragraph]

## [Partner B]
[LLM-generated paragraph]

## [Partner C]
[LLM-generated paragraph]

## Closer
[Hand-written by editor — what should the reader do next]
```

## Anti-patterns

- **Don't auto-publish.** The Notion page is the deliverable. A human reads, edits, sends.
- **Don't run the LLM on raw events without grouping.** Group first, run per-partner. Better signal.
- **Don't generate the intro and closer with the LLM.** Those are voice-critical and short. Write them by hand. The LLM handles the middle.

## Credentials needed

- CRM API credential
- Ad account credentials
- Support tool credential (Zendesk, Intercom, etc.)
- LLM API key
- Notion integration token
- Slack OAuth

## How to verify it's running

- Manually trigger the workflow
- Check Notion within 2 minutes — a new page should appear in the Newsletter Drafts database
- Slack should have a link

## Extensions

- Add image/screenshot generation for top campaigns (use the Nano Banana 2 MCP from outside n8n, or call OpenAI's image API directly)
- Track which paragraphs survived the editor's pass — feed that back into the LLM as examples of what works
- A/B test subject lines by running the prompt twice with different temperature
