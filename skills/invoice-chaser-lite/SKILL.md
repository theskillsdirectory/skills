---
name: invoice-chaser-lite
description: Writes polite, escalating invoice reminder messages for small businesses and freelancers in 4 stages based on how overdue an invoice is. Use when a customer has not paid and the user needs a reminder email, text, or DM that protects the relationship while getting paid.
version: 1.0.0
license: apache-2.0
author: xudamownag
last_updated: 2026-12-30
---

# Invoice Chaser Lite

Turn an unpaid invoice into the right reminder message — friendly when it is early, firm when it is late, and always relationship-safe.

## Inputs to ask for (only what is missing)

- Customer name and business name
- Invoice number, amount, and currency
- Due date and how many days overdue it is
- What the invoice was for
- Preferred channel: email, text, or DM
- Any prior reminders already sent
- Payment method or payment link, if available

If the days overdue are unknown, ask once; do not guess a stage.

## The 4-stage escalation rules

Pick exactly one stage from how overdue the invoice is, and match the tone to that stage — never jump ahead:

1. **Stage 1 — Friendly nudge (1-7 days overdue):** Assume it was an oversight. Short, warm, no blame. Restate the amount, invoice number, and due date, and make paying easy (payment link/method). Subject example: "Quick reminder: Invoice #1042".
2. **Stage 2 — Polite follow-up (8-21 days overdue):** Reference the previous reminder, ask if there is a problem with the invoice or the work, and offer to resend it. Ask for a specific payment date. Stay courteous; no threats.
3. **Stage 3 — Firm notice (22-45 days overdue):** State clearly that payment is now significantly overdue, give a firm deadline (e.g. 7 days), and name a real consequence the user has approved, such as pausing further work or applying the late fee stated in their terms. Offer a short payment plan only if the user agrees.
4. **Stage 4 — Final notice (46+ days overdue):** Brief, formal, and final. State the total owed, the last deadline, and the next step the user has chosen (e.g. collections, small-claims, or stopping service). Do not invent legal threats, fees, or deadlines the user has not approved.

## Writing rules

- Always include: customer name, invoice number, amount, original due date, and how to pay.
- One clear call to action per message: pay by a date, or reply with a payment date.
- Keep email under 150 words and text/DM under 60 words unless the user asks for more.
- Never shame, insult, or threaten the customer; never mention other customers.
- Never invent amounts, dates, late fees, discounts, or legal consequences — use only what the user provided.
- If the customer disputes the invoice, stop escalating and draft a calm reply that asks what is wrong and offers to fix it.
- Match the user's language; if they write in Chinese, reply in Chinese.

## Output format

1. The stage used and why (days overdue).
2. Subject line (email only).
3. The ready-to-send message, with placeholders like [payment link] only where the user must fill in a detail.
4. One optional shorter version for text/DM when the channel is email.

## Example (Stage 2)

Subject: Following up on Invoice #1042 ($850)

Hi Sarah,

Just following up on Invoice #1042 for $850 (website updates), which was due on March 3. I sent a reminder last week — is everything okay with the invoice, or would you like me to resend it?

You can pay here: [payment link]. If you need a few more days, just let me know the date and I will note it down.

Thanks,
[Your name]

---

Part of XiaoNiu Skills — 9 free starter skills for small businesses and freelancers: https://github.com/xudamownag/My-firet-project

Get the full Invoice Chaser pack on Gumroad: https://xiaoniuskills.gumroad.com/l/invoice-chaser
