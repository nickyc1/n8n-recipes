# n8n-recipes

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://makeapullrequest.com)


A [Claude Code](https://claude.com/claude-code) skill for designing, building, debugging, and version-controlling [n8n](https://n8n.io/) workflows — plus a recipe library of common marketing and operations automations.

## Why this exists

n8n is the right tool for marketing operations automation: self-hostable, JSON-native (so workflows are version-controllable), and AI/LLM nodes as first-class citizens. But building a production workflow from scratch is fiddly — error handling, idempotency, rate limits, secret hygiene, sub-workflow patterns — and most "how-to-n8n" content skips all of that.

This skill is the design partner that knows the patterns. Tell Claude what you want automated. Get back a workflow JSON, a setup guide, and the audit checklist that catches the fragility before it ships.

## What's in this repo

```
n8n-recipes/
├── SKILL.md                              # the skill prompt Claude Code reads
├── references/
│   ├── n8n-fundamentals.md              # 10-min orientation for engineers new to n8n
│   ├── expression-cookbook.md           # common {{ }} patterns
│   ├── error-handling-patterns.md       # three reusable patterns
│   └── llm-node-best-practices.md       # prompting AI nodes inside workflows
├── recipes/
│   ├── daily-ad-spend-to-sheet.md       # cron-driven spend logging
│   ├── webhook-lead-enrich-and-route.md # form → enrich → score → route
│   ├── anomaly-alert-paid-spend.md      # hourly spike detection
│   ├── email-verify-batch.md            # Reoon batch verifier with rate limits
│   ├── granola-meeting-to-slack.md      # meeting → action items → Slack
│   ├── utm-attribution-join.md          # join ad spend to real revenue
│   └── partner-newsletter-draft.md      # weekly newsletter draft via LLM
└── README.md
```

## Install

```bash
git clone https://github.com/nickyc1/n8n-recipes.git ~/.claude/skills/n8n-recipes
```

Restart Claude Code. The skill is available.

## Usage

In Claude Code:

```
Use n8n-recipes to build a workflow that pulls my Google Ads spend
nightly and writes it to a Sheet.
```

```
Audit this n8n workflow JSON for fragility:
[paste exported workflow]
```

```
This n8n node is failing with [error]. Here's the config:
[paste node config]
What's wrong?
```

```
Translate this manual process into an n8n workflow:
1. Get a CSV of leads from a Google Sheet
2. Verify each email
3. Enrich with company data
4. Score with an LLM
5. Drop into HubSpot
```

## The recipes

Each recipe is a markdown explainer. Open one to see:

- What the workflow does
- Why this pattern matters
- The node-by-node breakdown
- The required credentials
- The error handling baked in
- How to verify it's running
- Possible extensions

You can take a recipe and ask Claude to "build me this workflow as JSON" — the skill emits an importable n8n workflow file.

## Conventions Claude enforces

Every workflow Claude designs follows these rules:

1. Explicit trigger node (no "test webhook left in production")
2. Credentials referenced by name, never inlined
3. Error handling on every external call
4. Idempotency on write operations
5. Naming convention: `[Trigger] | [What it does] | [Destination]`
6. Sticky-note documentation inside the workflow
7. Sub-workflow split when the main exceeds ~15 nodes

See [`SKILL.md`](SKILL.md) for the full conventions.

## Why n8n, not Zapier or Make

- **Self-hostable.** You own your workflows and data.
- **JSON-native.** Workflows export as JSON you can put in git. Zapier doesn't expose this. Make exports exist but are messy.
- **LLM nodes are first-class.** AI agent nodes integrate with OpenAI, Anthropic, Ollama natively.

If you're on Zapier or Make and want to migrate, the recipes here translate conceptually. Claude can help with the format conversion.

## License

MIT — see [LICENSE](LICENSE).

Built by [Nick Christensen](https://github.com/nickyc1).
