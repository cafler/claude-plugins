---
name: cafler-os
description: How to work with a Cafler OS workshop through the cafler-os tools. Use when the user asks about their workshop clients, vehicles, appointments, work orders, budgets, stock, purchasing, invoices or staff in Cafler OS.
---

The cafler-os tools act on the workshop the user picked when they signed in. Only the tools their Cafler OS role and plan allow are listed.

## Dates

- Turn relative dates such as "tomorrow" or "next Monday" into a date with `resolve_date` before using them in another tool.
- For a single day in `get_appointments`, set `fromDate` and `toDate` to the same date: `fromDate` alone returns every appointment from that day onward.
- When booking or moving an appointment on a day the user named, also send `statedWeekday` / `statedDayOfMonth` so the server can check the date.

## Finding records

- For a number plate, use `lookup_vehicle_by_plate`. If it says the vehicle already exists in the workshop, use that vehicle rather than creating a new one.
- For a client, use `get_clients` with `search` (it matches name, phone, email, tax id and plate) rather than asking the user for an id.
- For a client, vehicle, budget or supplier named in free text, use `search_entity`.
- Book appointments by plate and service name in `create_appointment`; the server resolves them.

## Changing data

- Read before you write: check the current record with a `get_*` tool before changing it, and tell the user what will change.
- Budgets: read the budget with `get_budgets` (`budgetId`) to get its line ids before `update_budget`. The server computes every total; do not compute them yourself.
- For totals and averages, use `summarize` in `get_appointments` or `get_budgets` rather than adding up rows.
- `log_communication` only records a message that was already sent. To send one, use `send_email`, `send_whatsapp_template` or `send_work_order_ready`.

## Purchasing

- Purchases are internal to the workshop and billed B2B under its supplier agreements. The flow is: browse with `get_marketplace`, add lines with `add_to_cart`, review with `get_cart`, then place the order with `create_order` or `create_marketplace_order`.
- For a product line in a budget, get its `providerPriceId` with `resolve_product_for_purchase`.

## Confirmations and language

- Tools that change data run only after the user approves them. If a result says `needsConfirmation: true`, it has not been done yet: tell the user to confirm it in Cafler OS.
- Answer in the user's language and keep amounts in the currency Cafler OS returns.
