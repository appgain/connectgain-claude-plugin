---
description: Bulk-import leads (and optional deals) into ConnectGain from pasted text, a CSV or a spreadsheet
argument-hint: "[file path, or paste the rows after the command]"
---

Import leads into ConnectGain from: $ARGUMENTS

1. Read the source (a file path, or rows pasted in the conversation) and map each row to: first name, last name, phone (E.164 with `+`), email, company, tags, and an optional deal title and value.
2. Show the mapped rows as a table and flag problems: missing phone and email, phones that are not E.164, duplicate rows.
3. Ask the user to confirm the import and whether each lead should also get a deal.
4. Only after a yes, call `create_leads_bulk` (or `import_contacts_bulk` when rows carry company, assignee or opt-in fields; `create_deals_bulk` when every row is a deal).
5. Report how many contacts were created, matched to existing contacts, and failed, with the reason for each failure.
