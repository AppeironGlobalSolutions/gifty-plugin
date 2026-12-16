---
name: gift-card-lookup
description: Find a Gifty gift card and act on it - check status and balance, resend it to the recipient, or request a void. Use when the user asks about a specific gift card, a buyer or recipient, a code, an order reference, a gift that did not arrive, or wants one cancelled.
---

# Look up and act on a gift card

Answer in the user's language. Amounts come in minor units (`amount_minor`): divide by 100 and format with the currency (for ARS, 1000000 is $10.000).

## Find it

1. With a Gifty ID (`gift_...`), call `get_gift`.
2. With a code the customer holds, call `get_gift_balance` with `code`. It returns the gift ID, status, balance, currency and expiry. For the original and redeemed amounts, call `get_gift` with that ID. Do not repeat the code back in full: refer to it by its last 4 characters.
3. Otherwise call `search_gifts`. It filters only by one `status`, a creation date range (`created_gte`, `created_lte`), `source` or `external_reference` (for example the store order number). If several match, list them briefly (date, amount, status) and ask which one.

Valid statuses: `issued`, `sent`, `opened`, `partially_redeemed`, `redeemed`, `expired`, `voided`, `clawed_back`, `cancelled`. A gift that can still be used is `issued`, `sent`, `opened` or `partially_redeemed`. There is no "active" status: to find usable gifts, search by date range and keep those statuses, or search each status.

Gifty does not search by recipient or buyer, and lookups never return names, emails or codes. If the user only has an email, ask for the order number, the gift ID or the code, or point them to the gift list in https://app.gifty.lat.

## Report it

Give status, original amount, redeemed amount, balance, currency and expiry (from `get_gift`). Say plainly when a gift is expired, voided or fully redeemed.

## Resend it

`resend_gift` sends the gift again through the channels the user picks (email or WhatsApp). Before calling it, confirm the gift and the channel. Generate one `idempotency_key` for this resend and reuse it if you retry the same call.

## Request a void

`request_gift_void` only creates a request: a person approves it in the dashboard, and voiding does not refund the buyer. Ask for the reason, confirm the gift and say both things before calling it. Share the `approval_url` from the result.
