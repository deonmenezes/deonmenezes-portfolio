---
name: deal-hunter
description: Find the cheapest real price for any product (a phone, headphones, shoes, even underwear) during Black Friday or any sale, using three parallel agents - a researcher, a price scanner and a coupon hunter - and return one verified best-deal answer. Use when the user says "find me the best deal on X", "cheapest X", "Black Friday deal for X", "is this a good price", "find coupons for X", or pastes a product link and asks if it's worth it.
---

# deal-hunter

Goal: the lowest REAL total price (product + shipping + tax - coupons - card offers) for exactly the product the user wants,
from a trustworthy seller, with proof. Never buy anything, never sign up, never enter payment details.

## 0. Pin down the product (ask only if missing)
Product + exact variant (model, storage, size, colour), country/currency, budget, deadline, and whether used/refurbished is OK.
If the user gave a link, read it first.

## 1. Spawn three agents IN PARALLEL (one message, three Agent calls)

**Agent A - Researcher.** Confirm the exact product and its fair price: launch price, typical street price over the last 3-6 months
(price-history sites, e.g. Keepa/camelcamelcamel/PriceHistory/PriceBefore for India), known fake-MRP patterns, the newer/older model
trap (is a new version coming soon?), and 2 cheaper alternatives that are genuinely as good. Output: fair price range + verdict rules.

**Agent B - Price scanner.** Check the live price on every major store for the user's country (India: Amazon.in, Flipkart, Croma,
Reliance Digital, Vijay Sales, Tata CLiQ, the brand's own store; US: Amazon, Best Buy, Walmart, Target, brand store; plus relevant
specialist stores). For each: price now, shipping, seller name (official/authorised?), delivery date, return policy, and bank/card
offers shown on the page. Read the actual product pages, not search snippets. Flag blocked pages instead of guessing.

**Agent C - Coupon hunter.** For each store Agent B found, find coupon/promo codes and stackable offers: the store's own offer page,
bank and card offers, UPI/wallet cashback, first-order codes, app-only prices, newsletter codes, student discounts, cashback portals.
Mark each code as verified-on-official-page / seen-recently / unverified. Never invent codes.

## 2. Combine (the main agent)
Compute the final payable price per store: price + shipping + tax - realistic stackable discounts (only ones the user qualifies for;
ask which bank cards/UPI they have if it matters). Check against Agent A's fair range: call out fake discounts (inflated MRP,
"effective price" with max trade-in, price raised before the sale).

## 3. Answer (short)
1. **Best deal:** store, final price, how to get it (coupon/card), link, ends when, seller and return policy.
2. Runner-up and the cheapest alternative product, if worth it.
3. Verdict: "buy now" / "fair, no rush" / "fake deal, wait" with one reason from the price history.
4. A table of every store checked (price, shipping, offers, final).
Every price must have a link and the time it was checked.
