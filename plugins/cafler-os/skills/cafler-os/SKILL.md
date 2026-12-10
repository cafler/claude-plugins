---
name: cafler-os
description: How to work with a Cafler OS workshop through the cafler-os tools. Use when the user asks about their workshop clients, vehicles, appointments, work orders, budgets, stock, purchasing, invoices or staff in Cafler OS.
---

The cafler-os tools act on the workshop the user picked when they signed in. Only the tools their Cafler OS role and plan allow are listed.

- Turn relative dates such as "tomorrow" or "next Monday" into a date with `resolve_date` before using them in another tool.
- When the user gives a number plate, find the vehicle with `lookup_vehicle_by_plate`. For a client, vehicle or order named in free text, use `search_entity`.
- Read before you write: check the current record with a `get_*` tool before changing it, and tell the user what will change.
- Tools that change data run only after the user approves them. If a result says it needs confirmation, tell the user to confirm it in Cafler OS.
- Answer in the user's language and keep amounts in the currency Cafler OS returns.
