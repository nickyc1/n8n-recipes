---
name: n8n-recipes
description: Design, build, debug, and version-control n8n workflows from Claude Code. Use when asked to "build an n8n workflow", "fix this n8n node", "automate this with n8n", "explain this n8n JSON", or to translate a manual marketing process into an n8n pipeline. Includes a recipe library of common marketing automations.
---

# n8n Recipes

A Claude Code skill for working with [n8n](https://n8n.io/) — the open-source workflow automation tool. Use Claude as the design partner that translates "I want to automate X" into a working n8n workflow JSON.

## When to use this skill

Five common triggers:

1. **"Build an n8n workflow that does X"** — Claude designs the workflow, emits the importable JSON, and explains each node.
2. **"Debug this n8n node"** — paste the failing node config + error, Claude diagnoses.
3. **"Translate this manual process into n8n"** — Claude walks the existing process, identifies the nodes, builds the workflow.
4. **"Audit this n8n workflow"** — paste the exported JSON, Claude reviews for fragility, missing error handling, secrets in plaintext, etc.
5. **"Recommend a recipe for [marketing problem]"** — Claude pulls from `recipes/` or designs new.

## What this skill knows

n8n core concepts:

- **Workflow** — a graph of nodes connected by edges, triggered by an event or schedule
- **Node** — a single step. Categories: Trigger, Action, Data Transformation, Flow Control, LLM
- **Credentials** — connection details for external services (stored in n8n, referenced by name)
- **Expressions** — JavaScript snippets in `{{ }}` for dynamic values from previous nodes
- **Items** — the data array flowing between nodes (n8n is item-based, not row-based)

## Conventions the skill enforces

Every workflow Claude designs follows these rules:

1. **Trigger first.** Every workflow starts with a Webhook, Cron, Manual, or Event trigger node. Be explicit about which.
2. **No secrets in node config.** Credentials are referenced by name. API keys are stored in n8n's Credentials store, never inlined.
3. **Error handling on every external call.** External API nodes get an "Error Trigger" path that logs to your chosen destination (Slack, Sheet, file).
4. **Idempotency for write operations.** If a workflow can run twice on the same input, it must not duplicate the result. Use lookup-before-write patterns.
5. **Naming convention.** `[Trigger Type] | [What it does] | [Final destination]`. Example: `Webhook | Enrich lead with RocketReach | Google Sheet`.
6. **Comments inside the workflow.** Sticky-note nodes documenting the why, not the what.
7. **One workflow, one responsibility.** Long chains get split into sub-workflows called via "Execute Workflow" nodes.

## The recipe library

Each recipe is a JSON file you can import directly into n8n, plus a markdown explainer.

| Recipe | Trigger | What it does |
|---|---|---|
| [`daily-ad-spend-to-sheet`](recipes/daily-ad-spend-to-sheet.md) | Cron 9am daily | Pulls yesterday's Google Ads spend via the API and appends a row to a Google Sheet |
| [`webhook-lead-enrich-and-route`](recipes/webhook-lead-enrich-and-route.md) | Webhook (form submission) | Enriches a new lead via Hunter/RocketReach, scores it with an LLM node, routes to Slack or CRM by score |
| [`anomaly-alert-paid-spend`](recipes/anomaly-alert-paid-spend.md) | Cron hourly | Compares last hour's ad spend to a rolling 7-day average; if 2x+ spike, posts to a Slack channel |
| [`email-verify-batch`](recipes/email-verify-batch.md) | Manual or Sheet trigger | Runs Reoon verification on a column of emails, writes statuses back to the sheet, respects rate limits |
| [`granola-meeting-to-slack`](recipes/granola-meeting-to-slack.md) | Schedule every 30 min | Pulls new Granola meetings, extracts action items via an LLM node, posts a summary to Slack |
| [`utm-attribution-join`](recipes/utm-attribution-join.md) | Cron daily | Joins ad-platform spend to your order data via UTMs, writes a `campaign_performance` view to your warehouse |
| [`partner-newsletter-draft`](recipes/partner-newsletter-draft.md) | Manual | Pulls partner activity from the last 7 days, generates a draft newsletter via an LLM node, opens a Notion page for review |

## How Claude designs a workflow from scratch

When you say "build me a workflow that does X," Claude follows this pattern:

1. **Ask 3-5 clarifying questions.** What triggers it? What's the end state? Where does data go? What credentials are available? What's the failure mode?
2. **Sketch the graph.** Plain English: "Cron at 9am → Google Ads API node → IF spend > threshold → Slack notify → log to Sheet."
3. **Emit the JSON.** Output a complete n8n workflow JSON you can paste into the n8n UI via Import.
4. **Provide setup notes.** Which credentials you need to create in n8n, expected runtime, where you'd see failures.
5. **Suggest improvements.** "I noticed this is a write workflow without idempotency. Want me to add a lookup-before-write pattern?"

## How Claude debugs a node

Paste the failing node config + error. Claude:

1. Reads the node type and parameters
2. Identifies the most common failure causes for that node type (rate limit, auth, malformed expression, type mismatch in items array)
3. Asks for the exact error text and the input data shape
4. Proposes a fix as a corrected node config
5. Suggests an error-trigger branch if one isn't present

## How Claude audits a workflow

Paste the exported JSON. Claude returns a checklist:

- [ ] Every external call has error handling
- [ ] No API keys or tokens in plaintext
- [ ] Trigger is explicit (not "test webhook left in production")
- [ ] Idempotency on write operations
- [ ] Sub-workflows are split where the main workflow exceeds ~15 nodes
- [ ] Sticky-note documentation present
- [ ] Naming convention applied

Flag any failures. Propose specific node-level fixes.

## Why n8n vs. Zapier / Make / etc.

This skill is opinionated toward n8n for three reasons:

1. **Self-hostable.** You own your workflows and data. No platform lock-in.
2. **JSON-native.** Workflows export as JSON you can version-control in git. Zapier doesn't expose this. Make exports are messier.
3. **LLM nodes are first-class.** n8n's AI nodes are well-integrated with OpenAI, Anthropic, Ollama. The "build an automation with an AI step" pattern is native.

If you're on Zapier or Make and want to migrate, the recipes here translate conceptually but the import format differs. Claude can help with the translation.

## References

- [`references/n8n-fundamentals.md`](references/n8n-fundamentals.md) — quick concept guide for engineers new to n8n
- [`references/expression-cookbook.md`](references/expression-cookbook.md) — common `{{ }}` patterns
- [`references/error-handling-patterns.md`](references/error-handling-patterns.md) — three reusable patterns
- [`references/llm-node-best-practices.md`](references/llm-node-best-practices.md) — prompting AI nodes inside workflows

## Outputs

Every workflow Claude produces lands in two places:

- `output/<workflow-name>.json` — the importable workflow file
- `output/<workflow-name>.md` — a 1-page operator runbook (what it does, credentials needed, how to verify it's running)

Both go into your project's git so workflows are version-controlled. n8n's hosted version has its own UI for workflow versioning, but git is more honest.
