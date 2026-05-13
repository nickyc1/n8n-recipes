# Recipe: Granola meetings to Slack summary

Polls Granola for new meetings every 30 minutes during business hours. For each new meeting, extracts a 5-bullet summary plus action items via an LLM node, posts to a private Slack channel for review.

## What it does

1. Schedule trigger fires every 30 min, 8am–7pm weekdays
2. Reads `last_checked` state from n8n's static workflow data
3. Calls a small SSH/HTTP endpoint that returns new Granola meetings since `last_checked` (see the [`granola-action-items`](https://github.com/nickyc1/granola-action-items) skill)
4. For each new meeting:
   - Loads the transcript and panel content
   - Sends to an LLM with the [`granola-action-items`](https://github.com/nickyc1/granola-action-items) hallucination-prevention prompt
   - Posts the summary + action items to a private Slack channel
5. Updates `last_checked`

## Why this exists

Granola gives you the transcript. It doesn't push action items to where your team lives. n8n bridges Granola → Slack with an LLM in the middle for summarization.

## Nodes

| # | Node | Type | Notes |
|---|---|---|---|
| 1 | Schedule Trigger | Trigger | Cron `*/30 8-19 * * 1-5` |
| 2 | Code: read state | Code | `$workflow.staticData` for `last_checked` |
| 3 | HTTP: fetch new meetings | Action | Calls the Granola parser |
| 4 | Split Items | Flow | One item per meeting |
| 5 | Anthropic / OpenAI: summarize | LLM | Structured output with `summary[]`, `action_items[]` |
| 6 | Code: validate (grep transcript for each action item) | Code | Hallucination prevention |
| 7 | Slack: Post Message | Action | Formatted summary with action items |
| 8 | Code: update last_checked | Code | Write timestamp back to static data |

## Hallucination prevention

This is the critical step. The LLM will confidently invent action items that don't appear in the transcript. The Code node after the LLM must:

1. For each action item the LLM returned, extract 2-3 keywords
2. Grep the transcript for those keywords
3. If no match, DELETE the action item from the output
4. Log the removed action item to a sheet so you can audit later

```javascript
const meeting = $node["Fetch meetings"].json;
const llmOutput = $node["LLM"].json;

const verified = [];
const removed = [];

for (const action of llmOutput.action_items) {
  const keywords = action.action.toLowerCase().match(/\b\w{4,}\b/g) || [];
  const transcriptLower = meeting.transcript.toLowerCase();
  const found = keywords.some(kw => transcriptLower.includes(kw));
  
  if (found) {
    verified.push(action);
  } else {
    removed.push({ ...action, reason: 'no transcript match' });
  }
}

return [{ json: { ...llmOutput, action_items: verified, removed } }];
```

## The LLM prompt

```
You are extracting summary and action items from a meeting transcript.

RULES:
1. Action items must be explicitly committed in the transcript. "I will...",
   "Let me...", "Can you...", or someone was directly assigned. Not "we should
   look into..." or "maybe we could..."
2. Attribute each action to the person who committed or was assigned. Do not
   invent attribution.
3. If you are not sure, leave the item out. Hallucinated action items are
   worse than missing ones.

Return JSON:
{
  "summary": [string, string, string, string, string],
  "decisions": [string],
  "action_items": [{ "owner": string, "action": string, "due": string|null }]
}

Transcript:
{{ $json.transcript }}

Panel content:
{{ $json.panels }}
```

## Credentials needed

- A path or SSH credential to read Granola's local cache
- An LLM API key
- Slack OAuth

## Slack message template

```
📋 *{{ $json.title }}*
📅 {{ $json.date }} | 👥 {{ $json.attendees.join(', ') }}

*Summary:*
• {{ summary[0] }}
• {{ summary[1] }}
• {{ summary[2] }}
• {{ summary[3] }}
• {{ summary[4] }}

*Decisions:*
{{ decisions formatted as bullets }}

*Action Items:*
{{ for each action_items: <@SLACK_ID> action — due date }}
```

## Why polling, not webhook?

Granola doesn't expose webhooks. Polling is the only option. Every 30 minutes is enough — meetings finish, you get the summary within 30 min, which is fast enough.

## How to verify it's running

- Have a quick meeting via Granola
- Wait up to 30 min
- Check Slack for the formatted summary

If the action items look off, check the `removed` log in the Code node output to see what the verification step caught.
