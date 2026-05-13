# Recipe: Email verification batch processor

Takes a column of emails in a Google Sheet, verifies each through Reoon (or another verifier), and writes statuses back to the sheet. Respects rate limits.

## What it does

1. Manual trigger (or scheduled if you want it nightly)
2. Reads emails from a Google Sheet column
3. Filters to only unverified rows
4. For each row, calls the Reoon verifier API
5. Writes the verification status back to the sheet
6. Respects per-minute and per-day rate limits
7. Logs a summary at the end

## Why this exists

If you're enriching leads or scraping prospects, you'll end up with a sheet of unverified emails. Sending to them blasts your domain reputation. Manually copy-pasting through a verifier UI is a waste of life.

This recipe is the batch verifier you build once and reuse forever.

## Nodes

| # | Node | Type | Notes |
|---|---|---|---|
| 1 | Manual Trigger | Trigger | Or Schedule for nightly |
| 2 | Google Sheets: Read | Action | Read full sheet |
| 3 | Code: filter unverified | Code | Keep only rows where `verification_status` is empty |
| 4 | Split In Batches | Flow | Batch size: 60 (matches 1/sec rate limit) |
| 5 | HTTP: Reoon verify | Action | One call per row in batch |
| 6 | Code: shape result | Code | Map Reoon response to sheet schema |
| 7 | Google Sheets: Update Row | Action | Write status back to the source row |
| 8 | Wait | Flow | 60 seconds between batches |
| 9 | (Loop back to step 4) | | |
| 10 | Slack: Summary | Action | "Verified N emails. Safe: X, Catch-all: Y, Invalid: Z" |

## Rate limit handling

Reoon's free tier is ~4,500/day with a per-minute limit. The recipe respects both:

- 60 calls per minute via the Split In Batches + Wait 60s pattern
- Daily cap via a Set node that checks how many runs have happened today (use n8n's static workflow data)

Modify the wait to match whatever verifier you use:

- Hunter: 100/min on paid plans
- ZeroBounce: similar tiered limits
- NeverBounce: per-second limits

## Confidence policy

When writing back to the sheet, use this status mapping:

| Reoon status | Sheet value | Action |
|---|---|---|
| `safe` | `safe` | Use this email |
| `role_account` | `role` | Use, but note it's a team inbox |
| `catch_all` | `catch_all` | Risky, often a B2B domain accepting everything |
| `unknown` | `unknown` | Treat as catch_all |
| `invalid` | `invalid` | Do not send to |
| `disposable` | `disposable` | Do not send to |

## Idempotency

The "filter unverified" Code node is what makes this idempotent. You can run the workflow ten times and only the un-checked rows get processed.

If a row's status is `unknown` and you want to retry it, clear the status column for that row and re-run.

## Error handling

- Pattern 1 (Error Trigger) → Slack on any workflow failure
- Pattern 2 (Continue On Fail) on the HTTP node — one bad row shouldn't kill the batch
- If 5 consecutive Reoon calls 429, halt the workflow and notify

## Credentials needed

- Google Sheets OAuth
- Reoon API key (or your chosen verifier)
- Slack OAuth (for the summary)

## How to verify it's running

- Check the sheet — the `verification_status` column should populate as the workflow runs
- The Slack summary at the end shows totals
- n8n's Executions log shows green with N successful items

## Extensions

- Add a "credits used today" counter that hard-stops if you're approaching daily quota
- Multi-provider fallback: try Reoon first, if it returns `unknown`, fall through to Hunter or Dropcontact
- Cache by domain: if `acme.com` is `catch_all`, every subsequent `acme.com` email gets the same status without a fresh API call
