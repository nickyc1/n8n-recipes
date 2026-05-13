# Recipe: Anomaly alert on paid spend

Watches your Google Ads (or Meta) account hourly. If spend in the last hour is 2x+ the rolling 7-day hourly average, fires an alert to Slack with a specific human follow-up.

## What it does

1. Cron trigger fires hourly
2. Pulls last hour's spend per campaign
3. Pulls last 7-day hourly average spend per campaign (from your historical sheet, see `daily-ad-spend-to-sheet.md`)
4. Calculates the ratio
5. If any campaign exceeds the threshold, posts an alert to Slack with the campaign name, the spend, the ratio, and a "Pause this campaign?" button

## Why this exists

Google Ads can overspend a daily budget by 2x. Meta can let an ad set ramp 10x in an hour if Advantage+ thinks it's profitable. By the time you notice in the UI the next morning, $2K is gone.

This recipe catches it hour-by-hour.

## Nodes

| # | Node | Type | Notes |
|---|---|---|---|
| 1 | Schedule Trigger | Trigger | Cron `0 * * * *` (top of every hour) |
| 2 | HTTP: GAQL last hour | Action | Spend per campaign, last hour |
| 3 | Google Sheets: Read history | Action | Read the spend log sheet, last 7 days |
| 4 | Code: compute baselines | Code | Per-campaign hourly average, std deviation |
| 5 | Code: detect anomalies | Code | Flag campaigns where current > baseline * 2 |
| 6 | IF: any anomaly | Flow | Branch |
| 7 | Slack: Post Message with buttons | Action | "Anomaly on [campaign]. Spend $X (Y× baseline). Pause?" |
| 8 | Webhook receiver (separate workflow) | Trigger | Receives the Slack button click and pauses the campaign |

## The detection logic (Code node)

```javascript
const items = $input.all();
const baselineHours = 168; // 7 days

const anomalies = [];

for (const item of items) {
  const { campaign_name, current_hour_spend, history } = item.json;
  
  // history is an array of past hourly spend values
  const avg = history.reduce((a, b) => a + b, 0) / history.length;
  const ratio = current_hour_spend / avg;
  
  if (ratio >= 2.0 && current_hour_spend > 50) {  // ignore noise on tiny campaigns
    anomalies.push({
      json: {
        campaign_name,
        current_hour_spend,
        baseline_avg: avg.toFixed(2),
        ratio: ratio.toFixed(2),
        message: `Anomaly: ${campaign_name} spent $${current_hour_spend} in the last hour (${ratio.toFixed(1)}× baseline of $${avg.toFixed(2)})`,
      },
    });
  }
}

return anomalies;
```

## Slack message template

```
⚠️ Paid spend anomaly
Campaign: {{ $json.campaign_name }}
Last hour: ${{ $json.current_hour_spend }} ({{ $json.ratio }}× baseline)
Baseline (7-day hourly avg): ${{ $json.baseline_avg }}

Options:
[Pause Campaign] [Ignore — Expected] [Snooze 4h]
```

Use Slack's interactive block kit. The button click hits a separate n8n webhook that handles the action.

## Credentials needed

- Google Ads OAuth (or Meta API token)
- Google Sheets OAuth
- Slack OAuth (need bot scope for interactive messages)

## Why baseline from your own sheet, not from Google?

Google's "Recommendations" tab flags some anomalies but is delayed and noisy. Your own sheet of historical hourly spend gives you exact baselines per campaign and lets you tune thresholds.

## Tuning the threshold

- Start at 2x with a $50 floor (so a $5 → $10 jump doesn't fire)
- After a week of alerts, look at the false positives
- For volatile campaigns (PMax, Advantage+), bump to 3x
- For stable campaigns (Branded Search), keep at 1.5x

## Possible extensions

- Pause the campaign automatically if spend exceeds 5x baseline AND zero conversions in the last hour (combine with the conversion data from GAQL)
- Roll up multiple alerts into a single Slack message instead of one per campaign
- Apply the same pattern to Meta and run both in parallel
