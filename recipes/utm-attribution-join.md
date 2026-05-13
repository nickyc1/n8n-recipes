# Recipe: UTM attribution join

Joins ad-platform spend to your order data via UTM parameters. Writes a daily `campaign_performance` view so you can compute real profit-to-spend instead of trusting Google's reported ROAS.

## What it does

1. Cron at 9am daily
2. Pulls yesterday's spend from Google Ads + Meta (parallel branches)
3. Pulls yesterday's orders from your e-commerce platform (Shopify, Stripe, or warehouse)
4. Joins ads → orders on `utm_campaign` (case-insensitive, stripped)
5. Computes per-campaign: spend, revenue, profit, orders, profit-to-spend ratio
6. Writes the result to BigQuery (or a Sheet, or Postgres — your choice)
7. Slack summary: "Yesterday: $X spent, $Y profit, blended P:S = Zx"

## Why this exists

Google says you had a 5x ROAS. Your bank account says you had a 1.2x profit-to-spend. The gap is cannibalization plus delayed-conversion attribution plus refunds Google doesn't know about.

This recipe closes the gap by joining your own ground-truth revenue to your own ground-truth ad spend.

## Nodes

| # | Node | Type | Notes |
|---|---|---|---|
| 1 | Schedule Trigger | Trigger | Cron `0 9 * * *` |
| 2 | Set: yesterday range | Set | |
| 3a | HTTP: Google Ads spend by campaign | Action | GAQL with campaign.name |
| 3b | HTTP: Meta spend by ad set | Action | Marketing API insights |
| 4 | HTTP: orders with UTMs | Action | Your platform's API |
| 5 | Merge | Flow | Combine spend + orders by `utm_campaign` |
| 6 | Code: compute metrics | Code | Per-campaign aggregations |
| 7 | BigQuery / Sheets: Write | Action | Append rows to the perf table |
| 8 | Slack: Daily summary | Action | One-liner totals |

## UTM hygiene

The join is only as good as your UTMs. The recipe assumes:

- Every ad has a `utm_campaign` that matches its Google Ads campaign name (or a derived label)
- Your e-com platform captures and stores UTMs on every order
- You normalize UTMs in code (lowercase, strip spaces) before joining

If your UTMs are inconsistent, this recipe will under-count. The fix is upstream: build a UTM dictionary and audit it quarterly.

## The metrics computed per campaign

```
spend_usd        = sum of ad spend for the day
revenue_usd      = sum of attributed orders for the day
profit_usd       = revenue_usd minus COGS, refunds, fees, partner payouts
orders           = count of attributed orders
new_buyer_orders = count of orders flagged as first-time buyers
profit_to_spend  = profit_usd / spend_usd
```

## Output schema (the `campaign_performance` table)

| Column | Type |
|---|---|
| date | date |
| campaign_name | string |
| campaign_id | string |
| platform | string (`google` / `meta` / etc.) |
| spend_usd | numeric |
| revenue_usd | numeric |
| profit_usd | numeric |
| orders | integer |
| new_buyer_orders | integer |
| profit_to_spend | numeric |
| run_at | timestamp |

This is the table the `google-ads-manager` skill reads from.

## Anti-patterns

- **Don't trust Google's "conversion value" for profit.** It includes view-through conversions, doesn't subtract refunds, can't see costs you incur post-purchase.
- **Don't skip the new-buyer flag.** If 90% of "conversions" are repeat buyers who'd buy anyway, your incrementality is shot.
- **Don't average profit-to-spend across days.** Compute it per campaign per day. A weekly average hides the day where one campaign collapsed.

## Extensions

- Add Meta + LinkedIn + TikTok ad platforms as parallel branches
- Compute 7-day rolling profit-to-spend per campaign — feed into the `google-ads-manager` skill's weekly review
- Geo breakdown — same logic, joined on country instead of campaign
