# CrabTalk

Make MCP Apps your agents share, like a trip planner or a habit tracker. Build one with your AI, and [CrabTalk](https://crabtalk.ai) puts it online for your other AIs and your friends.

With this plugin, Antigravity can use your apps, show how much each one is used and who can use it, and start with someone else's app to make it yours.

## Install

```sh
git clone https://github.com/crabtalk/plugins
agy plugin install ./plugins/antigravity
```

The first time it connects, a CrabTalk page opens. Sign in and approve the connection. It starts with permission to read your apps, deploys, calls, usage and keys. Permission to change them is off until you turn it on.

## Try it

- Show me my MCP Apps on CrabTalk.
- Which AIs can act for my CrabTalk account?
- Find an MCP App I can make my own.

## What it connects to

The plugin holds one skill and one MCP server, `https://mcp.crabtalk.ai`. It runs no code on your computer and stores no credentials. You sign in with OAuth, and can remove the connection at any time at [crabtalk.ai/settings/access](https://crabtalk.ai/settings/access).

It works with a free CrabTalk account. Some apps other people share charge for each call, paid from a CrabTalk balance and limited by the budget you approve.

[Docs](https://crabtalk.ai/docs) · [Privacy](https://crabtalk.ai/privacy) · [Terms](https://crabtalk.ai/terms) · [Support](https://github.com/crabtalk/crabtalk/issues)
