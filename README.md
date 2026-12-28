# CrabTalk

Make MCP Apps your agents share, like a trip planner or a habit tracker. Build one with your AI, and [CrabTalk](https://crabtalk.ai) puts it online for your other AIs and your friends.

With this plugin, Claude can:

- **Make an app:** write it, test it and put it online, once you approve.
- **Use your apps:** the same app and the same data in every AI you connect.
- **Show how they're doing:** calls each day, who can use each app, and what's left of your plan.
- **Start from someone else's:** copy a public app and make it yours.

## Try it

- Show me my MCP Apps on CrabTalk.
- Which AIs can act for my CrabTalk account?
- Find an MCP App I can make my own.

## What it connects to

The plugin holds one MCP server, `https://mcp.crabtalk.ai`, and six skills. It has no hooks or scripts, and stores no credentials.

- **What it sends:** what Claude passes to a CrabTalk tool goes to that server, and on to the app the tool uses.
- **Sign-in:** the first time it connects, a CrabTalk page opens, where you sign in with OAuth and approve the connection. It starts with permission to read your apps, deploys, calls, usage and keys. Permission to change them is off until you turn it on. Remove the connection at any time at [crabtalk.ai/settings/access](https://crabtalk.ai/settings/access).
- **Making apps:** one skill is for using apps, and five are for making them with the [`crab`](https://github.com/crabtalk/crabtalk) command, which you install yourself. Building an app with it downloads the Rust tools it needs.

It works with a free CrabTalk account. Some apps other people share charge for each call, paid from a CrabTalk balance and limited by the budget you approve.

[Docs](https://crabtalk.ai/docs) · [Privacy](https://crabtalk.ai/privacy) · [Terms](https://crabtalk.ai/terms) · [Support](https://github.com/crabtalk/crabtalk/issues)
