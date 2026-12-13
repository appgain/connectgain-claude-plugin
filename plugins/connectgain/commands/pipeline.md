---
description: Summarize the ConnectGain deal pipeline, optionally for a time range or owner
argument-hint: "[e.g. this week | owner Sara | stage negotiation]"
---

Summarize the user's ConnectGain deals. Scope: $ARGUMENTS (if empty, use deals created or updated in the last 30 days).

- Read deals with `list_records` on `deals`. Push the scope into the request rather than filtering locally: a date filter (e.g. `{"updated_at":"gte.<start of the range>"}`), `order: "updated_at.desc"`, and a `select` limited to the columns the summary needs. Page with `limit`/`offset` only while rows still match the scope, and stop after 5 pages — if more remain, say so and ask the user to narrow the range instead of reading the whole table.
- Report: number of deals and total value per stage, deals won and lost in the period, the 5 largest open deals, and open deals with no activity in 14+ days.
- Use the currency stored on the deals. Do not invent stage names: use the values present in the data.
- This is read-only. Do not update or create anything unless the user asks afterwards.
