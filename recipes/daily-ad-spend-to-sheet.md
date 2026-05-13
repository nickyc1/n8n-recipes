# Recipe: Daily ad spend to Google Sheet

Pulls yesterday's Google Ads spend via the API and appends a row to a Google Sheet. Run daily so you have a clean spend log without paying for a connector.

## What it does

1. Cron trigger fires at 9am every day
2. Calculates yesterday's date range
3. Calls the Google Ads API with a GAQL query for total spend, impressions, clicks, conversions
4. Builds a row from the response
5. Appends the row to a designated Google Sheet
6. Posts a one-line confirmation to Slack

## Why this exists

Most marketing teams don't have a clean daily spend log. They live in the Google Ads UI, which lies to you in subtle ways (delayed conversions, attribution windows). Owning your own spend table lets you join it to your real revenue data later (see the `utm-attribution-join` recipe).

## Nodes

| # | Node | Type | Notes |
|---|---|---|---|
| 1 | Schedule Trigger | Trigger | Cron `0 9 * * *` (9am daily, account timezone) |
| 2 | Set yesterday's dates | Set | Build `start_date` and `end_date` from `$now.minus({days: 1})` |
| 3 | HTTP Request: GAQL query | Action | POST to Google Ads API with auth from credential |
| 4 | Code: parse response | Code | Aggregate metrics from response into a flat object |
| 5 | Google Sheets: Append Row | Action | Append to the spend log sheet |
| 6 | Slack: Post Message | Action | "Daily spend logged: $X (Y conversions)" |

## Credentials needed

- Google Ads OAuth credential (n8n has a native credential for this)
- Google Sheets OAuth credential
- Slack OAuth or Webhook credential

## The GAQL query

```sql
SELECT
  metrics.cost_micros,
  metrics.impressions,
  metrics.clicks,
  metrics.conversions,
  metrics.conversions_value
FROM customer
WHERE segments.date BETWEEN '{{start_date}}' AND '{{end_date}}'
```

This pulls account-wide totals. For per-campaign rows, swap `FROM customer` for `FROM campaign` and add `campaign.id, campaign.name` to the SELECT.

## Sheet columns

| Column | Source |
|---|---|
| date | start_date |
| spend_usd | cost_micros / 1,000,000 |
| impressions | metrics.impressions |
| clicks | metrics.clicks |
| conversions | metrics.conversions |
| conversion_value_usd | metrics.conversions_value |
| run_at | $now |

## Error handling

- Pattern 1 (workflow-wide Error Trigger) → post to #ops-alerts
- Pattern 3 (retry sub-workflow) on the Google Ads API call (it rate-limits if you query too often)

## How to verify it's running

- Check the sheet at 9:15am — there should be a new row dated yesterday
- The Slack confirmation lands within 30 seconds of cron fire
- n8n's Executions log shows green for the workflow

## Possible extensions

- Per-channel breakdown (Search / PMax / Shopping / Display / YouTube)
- Per-country breakdown via `geographic_view`
- Add a comparison column ("Δ from 7-day avg") computed against historical rows
- Branch on anomaly: if spend deviates 2x+ from rolling average, post to a different Slack channel as an alert
