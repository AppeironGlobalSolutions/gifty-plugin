---
name: gift-card-report
description: Build a Gifty gift card report - sales, issued gift cards, redemptions, outstanding balance and campaign results for a period. Use when the user asks how gift cards are doing, how much they sold or redeemed, for a monthly summary, or about a campaign.
---

# Gift card report

Answer in the user's language. Amounts come in minor units: divide by 100 and format with the currency. Report each currency separately; never add different currencies together.

## Steps

1. Agree on the period. `get_metrics_summary` (sales, issued, redeemed and outstanding balance) only takes `current_month`, `last_month`, `last_30_days` or `all_time`. Use the one that matches the question and name it in the answer.
2. For other dates (for example "from October 1 to 7"), only redemptions can be measured exactly: call `get_redemption_metrics` with those dates (store local days, up to 366 days), and say that sales and issuance are available only for the four periods above.
3. For redemption detail by channel (online or in store), call `get_redemption_metrics`.
4. If the user asks about campaigns, call `list_campaigns`, then `get_campaign_metrics` for the ones that matter.
5. Some metrics depend on the store's plan. If a tool says a metric is not available on the plan, say so in one line and continue with the rest.

## Shape of the answer

- Start with the two or three numbers that answer the question.
- Then a small table by currency.
- Compare with the previous period only if you fetched it.
- Close with one practical observation, for example a high outstanding balance close to expiry, or a campaign with many visits and few sales.
