# ConnectGain plugin for Claude Code

Work with your ConnectGain CRM from Claude: search contacts, manage deals and
tasks, bulk-import leads, and message customers on WhatsApp, Messenger,
Instagram, Telegram, TikTok and SMS — in plain language.

The plugin bundles the ConnectGain MCP server
([`@appgain.io/connectgain-mcp-server`](https://www.npmjs.com/package/@appgain.io/connectgain-mcp-server), run through `npx`), a skill that teaches
Claude the tools and the safety rules, and a few slash commands.

## Install

You need Node.js 18+ and a ConnectGain API key (**Settings → API Keys →
Generate API Key** in ConnectGain; it is shown only once).

```text
/plugin marketplace add appgain/connectgain-claude-plugin
/plugin install connectgain@connectgain
```

Claude Code asks for your API key when the plugin is enabled and keeps it in
your system's secure storage. To change it later: `/plugin` → ConnectGain →
Configure.

Then run `/connectgain:setup` to check the connection.

## What the plugin runs and where your data goes

- It starts one local program with `npx`: the npm package
  [`@appgain.io/connectgain-mcp-server`](https://www.npmjs.com/package/@appgain.io/connectgain-mcp-server),
  at the exact version named in `.claude-plugin/plugin.json`. `npx` downloads it
  from the public npm registry.
- That program sends your API key and the requests Claude makes (searches,
  record changes, messages to send) over HTTPS to the ConnectGain API at
  `txpaxbxhnvnhsjwwaeoy.supabase.co`, which is hosted on Supabase. The records
  it returns become part of your Claude conversation.
- It sends nothing anywhere else and has no hooks.
- The ConnectGain tools need a local program that asks for your API key, so they
  work in Claude Code. They do not load in Claude on the web.

## Commands

| Command | What it does |
|---|---|
| `/connectgain:setup` | Shows the connected workspace and channels |
| `/connectgain:find <query>` | Finds contacts or companies by name, phone, email or tag |
| `/connectgain:pipeline [scope]` | Summarizes deals by stage, wins, losses and stale deals |
| `/connectgain:import-leads [file]` | Bulk-imports leads from a CSV, spreadsheet or pasted rows |
| `/connectgain:reply <customer> <message>` | Drafts a reply and sends it after you approve |

You don't need the commands: ask normally ("which leads came in from Instagram
this week?", "create a follow-up task for Noor tomorrow") and the
`connectgain-crm` skill guides Claude.

## Safety

- Everything runs as your API key's organization and nothing more.
- Claude shows you every customer message, delete and bulk change and waits for
  your approval before doing it.
- Messages are delivered for real and cannot be unsent.
- Revoke access any time by deleting the key in ConnectGain.

## Privacy and terms

- [ConnectGain Privacy Policy](https://docs.connectgain.cloud/privacy.html)
- [Appgain Terms of Service](https://www.appgain.io/tos), which cover ConnectGain as an Appgain brand

## Developing

The source of truth is `plugins/connectgain/` in the ConnectGain monorepo; the
public repo `appgain/connectgain-claude-plugin` is the customer-facing copy,
updated automatically when a change is merged. Do not edit the public repo by
hand. Bump `version` in `.claude-plugin/plugin.json` when the plugin changes,
so installed copies pick it up.
The plugin pins the MCP server to an exact version: when you release a new
server version, update the pin in `plugin.json` in the same pull request.

Validate after any change:

```bash
claude plugin validate plugins/connectgain
claude plugin validate .claude-plugin/marketplace.json
```

Try it locally without the marketplace: `claude --plugin-dir plugins/connectgain`.
