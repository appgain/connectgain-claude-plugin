---
name: connectgain-crm
description: Use the ConnectGain MCP tools to read and change a ConnectGain CRM workspace — contacts, companies, deals, tasks, conversations and messages — and to message customers on WhatsApp, Messenger, Instagram, Telegram, TikTok or SMS. Use whenever the user asks about their ConnectGain data, leads, pipeline, inbox or customers, or wants to send, import or update something in ConnectGain.
---

# Working with ConnectGain

The `connectgain` MCP server acts as the user's organization, authenticated with
their own `cg_` API key. Everything it does is real and immediate: there is no
draft mode and no undo.

## Pick the right tool

| Need | Tool |
|---|---|
| "Who am I connected as?" | `list_organizations` |
| Find a person by name, phone, email or tag | `search_contacts` |
| Find a company | `search_companies` |
| Filter or page through rows (`contacts`, `companies`, `deals`, `conversations`, `messages`, `tasks`, `projects`, `templates`, `channel_accounts`) | `list_records` |
| One row by id | `get_record` |
| Create / update / delete rows | `create_record`, `update_record`, `delete_record` |
| Many leads or deals at once | `create_leads_bulk`, `create_deals_bulk`, `import_contacts_bulk` |
| Deliver a message to a customer | `send_message` |
| Log a message without sending it | `insert_message` |
| Hand a chat from the AI bot to a human, or back | `bot_control` |

Prefer `search_contacts` over `list_records` for people: it is fuzzy and returns
company and assignee too. Prefer the bulk tools over looping `create_record`:
they match existing contacts by phone or email instead of creating duplicates.

## Rules that are not optional

1. **Confirm before anything a customer will see.** Before every `send_message`,
   show the exact text, the channel and the recipient, and wait for a yes. Never
   send in bulk or on a schedule without the user approving the list.
2. **Confirm before destructive or wide writes.** Before `delete_record`, any
   bulk tool, or an `update_record` that matches more than a handful of rows,
   say what will change and how many rows, and wait for a yes. Never pass
   `confirm_delete_all` or `confirm_update_all` unless the user explicitly asked
   to change every row of that resource.
3. **Phones are E.164 with a `+`** (e.g. `+201001234567`). If a number is local
   or ambiguous, ask for the country instead of guessing.
4. **WhatsApp Lite needs a sender.** Pass `conversationId` to reply in a thread,
   or `channelAccountId` + `to` to start one. Get channel ids from
   `list_records` on `channel_accounts` (`type: WHATSAPP_LITE`). Never guess
   which number sends.
5. **WhatsApp Cloud outside the 24-hour window needs an approved template.** If a
   free-text send is refused for that reason, say so and offer a template from
   `list_records` on `templates`.
6. **SMS has no inbound thread.** Every SMS is proactive: `to` + `message`.
7. **Respect opt-outs.** If a contact is opted out or unsubscribed (check `opt_in_status`), do not
   message them, even if asked; explain why.
8. **Report what actually happened.** Quote ids, counts and errors from the tool
   result. If a call fails, show the error rather than retrying blindly.

## Out of scope for this server

Pipelines and stages configuration, notes, bot flows, automation rules,
campaigns, team members, billing and API-key creation are not reachable with an
API key. Point the user to the ConnectGain dashboard
(https://dashboard.connectgain.cloud) for those.
