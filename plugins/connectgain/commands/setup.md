---
description: Check that ConnectGain is connected and show which workspace and channels are available
---

Verify the ConnectGain connection for the user.

1. Call `list_organizations` and report the organization name(s) this API key can see.
2. Call `list_records` on `channel_accounts` and list the connected channels (type, name, active or not). Do not print tokens or secrets if any appear.
3. If a call fails with an authentication error, tell the user the API key is missing or invalid, and how to fix it: create a key in ConnectGain under **Settings → API Keys**, then update it in Claude Code with `/plugin` → ConnectGain → Configure.

Finish with two or three example requests they can try next, such as "find contacts tagged vip" or "show deals created this week".
