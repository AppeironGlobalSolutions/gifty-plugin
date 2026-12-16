---
name: get-started
description: Explain what Gifty does and what the user can ask once the Gifty connector is connected. Use when the user is new to Gifty, asks what Gifty can do, asks how to connect their store, or the Gifty connector is not connected yet.
---

# Get started with Gifty

Gifty sells and manages gift cards for online stores (Tiendanube / Nuvemshop first, plus in-store sales). The connector works on the user's own Gifty store: what they sold, which gift cards are live, their balances, and their campaigns. It never moves money: issuing a gift card creates store credit in the merchant's own store.

Answer in the user's language. Gifty serves merchants in Spanish (Argentina and Latin America), Portuguese (Brazil) and English.

## Before the first request

- The user needs a Gifty account. A store gets one by installing Gifty from the Tiendanube / Nuvemshop app store, or at https://gifty.lat.
- Connecting asks the user to sign in to Gifty and choose **full access** or **read only**. Read only is enough for reports and lookups. Issuing, resending and void requests need full access.

## What to offer

Suggest two or three of these, matched to what the user said:

- "How much did I sell in gift cards this month?" (reports, see the gift-card-report skill)
- "Find the gift card for maria@example.com and tell me its balance." (lookups, see gift-card-lookup)
- "Send a $20,000 gift card to juan@example.com by email." (issuing, see issue-gift-cards)
- "How is my Christmas campaign doing?" (campaign metrics)
- "Resend the gift card that never arrived." (resend)

## Limits to state plainly

- Gift card codes are never shown in the chat.
- Gifty does not refund, transfer money or change the subscription plan. Billing and plan changes happen in the Gifty dashboard: https://app.gifty.lat.
- Voiding a gift card is a request that a person approves in the dashboard.
- Issuing through an assistant is limited per day (20 gift cards per credential, plus a daily amount cap per currency).

Help center: https://docs.gifty.lat. Developers: https://gifty.lat/en/developers. Support: soporte@gifty.lat.
