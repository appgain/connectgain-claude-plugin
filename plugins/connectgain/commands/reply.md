---
description: Draft and send a reply to a customer on their ConnectGain channel, after your confirmation
argument-hint: "<customer name or phone> <what to say>"
---

Help the user reply to a customer: $ARGUMENTS

1. Find the customer with `search_contacts`, then their most recent conversation with `list_records` on `conversations` (filter by the contact, `order: "last_message_at.desc"`, `limit: 5`). Read the recent messages with `list_records` on `messages`, filtered to that conversation, with `order: "created_at.desc"` and `limit: 20` — never read a thread unbounded.
2. Draft a reply in the customer's language and the tone of the thread. Keep it short.
3. Show the draft, the channel and the recipient, and ask for approval. Do not send anything yet.
4. After a clear yes, send it with `send_message` in that conversation (pass `conversationId`). For WhatsApp Lite never pick a sending number yourself.
5. Confirm delivery status from the tool result. If the send was refused (for example WhatsApp Cloud's 24-hour window), explain why and offer a template instead.
