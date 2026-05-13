# n8n Fundamentals

A 10-minute orientation for engineers and marketers new to n8n. If you've used Zapier or Make, this is where your mental model needs to update.

## The three concepts that matter most

### 1. Items, not rows

n8n is item-based. Every node receives an array of items as input. A typical item looks like:

```json
{
  "json": {
    "email": "alice@example.com",
    "company": "Acme"
  },
  "binary": {}
}
```

If a node returns 10 items, the next node runs 10 times by default (once per item). This is unlike Zapier, where each "step" runs once per trigger.

**Implication:** Always think about what shape your data is in. Use a "Set" node or a "Code" node to reshape items between steps.

### 2. Expressions

Anywhere you'd type a value, you can instead type `{{ }}` and reference data from previous nodes. The reference syntax:

```
{{ $node["Node Name"].json["field"] }}
{{ $json.email }}                       # current item
{{ $now }}                              # current timestamp
{{ $node["HTTP Request"].json["data"][0]["id"] }}
```

You can also write JavaScript inside `{{ }}`:

```
{{ $json.email.toLowerCase() }}
{{ $json.amount * 1.1 }}
```

Expressions are evaluated per-item.

### 3. Credentials

Never put an API key in a node parameter. Instead:

1. Go to n8n's Credentials page
2. Create a credential for the service (e.g., "Reoon API key")
3. Reference it in the node by name

This keeps secrets out of exported JSON and rotatable in one place.

## The node categories

| Category | Examples | Purpose |
|---|---|---|
| Trigger | Webhook, Cron, Manual, IMAP, Polling | Start a workflow |
| Action | HTTP Request, Google Sheets, Slack, Send Email | Do a thing |
| Data Transformation | Set, Code, Merge, Split In Batches | Reshape items |
| Flow Control | IF, Switch, Wait, Loop Over Items | Branching and pacing |
| AI / LLM | OpenAI, Anthropic, Vector Store, Agent | LLM-powered steps |
| Sub-workflow | Execute Workflow | Call another workflow |

## The "Execute Workflow" pattern

When a workflow exceeds ~15 nodes, split it. Build the second half as its own workflow with a "Workflow Trigger" entry node. Call it from the main workflow with "Execute Workflow."

Benefits:

- Easier to test individual segments
- Reuse common patterns (e.g., "log error to Slack") across workflows
- Smaller execution logs, easier to debug

## Webhooks: the swiss army knife

The Webhook trigger gives you an inbound URL. You can:

- Receive form submissions
- Receive Slack slash commands
- Receive third-party event payloads (Stripe, Shopify, custom)
- Build internal APIs you call from your own apps

Two modes:

1. **Test mode.** URL is unique per workflow, lives only while the workflow editor is open. Use during development.
2. **Production mode.** URL is stable once the workflow is activated. Use this once you flip the workflow on.

**Gotcha:** the test URL and production URL are different. Update your caller when you flip the workflow live.

## Error handling

Three patterns:

### Pattern 1: Error Trigger node

Add an "Error Trigger" entry node to a workflow. Whenever any other node in the same workflow errors, the Error Trigger fires with the error details. Useful for "post to Slack on any failure."

### Pattern 2: Continue On Fail

Set on individual action nodes. If checked, a node that errors emits the error into the data flow instead of halting the workflow. Useful when one bad row shouldn't kill a batch.

### Pattern 3: Sub-workflow for retries

Wrap a flaky API call in a sub-workflow. In the main workflow, call the sub-workflow inside a Loop Over Items node with a retry count. n8n's "Execute Workflow" node has built-in retry on the upcoming versions.

See `error-handling-patterns.md` for full examples.

## Polling vs. webhook triggers

For external services, you have two options:

- **Webhook trigger** — the service pushes events to your n8n URL. Fast, no API cost. Requires the service to support webhooks.
- **Polling trigger** — n8n polls the service's API on a schedule. Slower (lag between event and trigger), uses API quota. Works with any service that has an API.

Prefer webhooks. Fall back to polling only when webhooks aren't available.

## Self-hosting vs. n8n Cloud

This skill is opinionated toward self-hosted n8n for control. n8n Cloud is fine for getting started; you'll outgrow it when:

- You need credentials that aren't in the official integrations
- You need workflow JSON in git (Cloud exports work but it's manual)
- You hit execution count or workflow count limits

Self-hosting via Docker:

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```

Open `http://localhost:5678`. Done.

## What n8n is NOT good at

- **High-throughput data pipelines.** If you're moving > 1M items/day, use a proper ETL tool.
- **Real-time anything.** n8n is event-driven but not millisecond-level. For sub-second latency, build a dedicated service.
- **Long-running jobs.** Workflows over ~5 minutes get unwieldy. Split with Execute Workflow or kick off a job in your own backend.

For marketing automation, content workflows, agent orchestration, and most B2B integration work, it's the right tool.
