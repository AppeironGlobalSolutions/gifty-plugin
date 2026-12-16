---
name: issue-gift-cards
description: Issue Gifty gift cards from the chat, one or many (for example from a pasted list or spreadsheet of recipients). Use when the user wants to send, create or give gift cards, store credit or a compensation to customers, employees or a list of people.
---

# Issue gift cards

Issuing creates real store credit in the merchant's store and sends it to the recipient. Treat it as a confirmed action, never a guess. Answer in the user's language.

## 1. Gather the details

- Product: call `list_products`. If there is more than one gift card product, ask which. Use one of the product's amounts (`denomination_id`) or a free amount (`amount_minor`) when the product allows it. `amount_minor` is in cents: $20.000 is 2000000.
- Delivery: `email` (needs the recipient email), `whatsapp` (needs the phone with country code) or `code` (no message is sent; the merchant shares it).
- Optional: design (`list_designs`), sender name, message (up to 280 characters), validity in days, scheduled date, and an `external_reference` such as an order or ticket number.
- Leave `reason` at its default (`gift`).

## 2. Confirm before issuing

Show a short summary and wait for an explicit yes:

| # | Recipient | Delivery | Amount | Design |
|---|-----------|----------|--------|--------|

For a list, add the total per currency and the number of gift cards. If a row is missing an email or phone, or an amount looks wrong, ask about it before issuing anything.

## 3. Issue

- Call `issue_gift` once per recipient, in order.
- Give each recipient its own `idempotency_key` and keep it. If a call fails or times out, retry with the same key so the gift is never issued twice.
- `issue_gift` waits up to about 20 seconds. If the result is still `processing`, check it later with `get_issuance`.
- Assistant issuing is capped per day (20 gift cards per credential and an amount cap per currency). If the cap is reached, stop, report what was issued, and tell the user the rest can go out tomorrow or from https://app.gifty.lat.

## 4. Report

List each recipient with the result (issued, processing or failed, with the reason). Codes are never shown in the chat; the recipient gets the gift through the chosen channel.
