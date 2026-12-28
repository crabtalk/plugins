# CrabTalk

Make MCP Apps your agents share, like a trip planner or a habit tracker. Build one with your AI, and [CrabTalk](https://crabtalk.ai) puts it online for your other AIs and your friends.

With this plugin, your AI can:

- **Make an app:** write it, test it and put it online, once you approve.
- **Use your apps:** the same app and the same data in every AI you connect.
- **Show how they're doing:** calls each day, who can use each app, and what's left of your plan.
- **Start from someone else's:** copy a public app and make it yours.

## Install

- **Claude Code:** `claude plugin install crabtalk --marketplace crabtalk/plugins`
- **Codex:** `codex plugin marketplace add crabtalk/plugins`, then `codex plugin add crabtalk@crabtalk`
- **Antigravity:** `agy plugin install https://github.com/crabtalk/plugins/tree/agy`
- **Grok Build:** `grok plugin install crabtalk/plugins@grok`
- **ChatGPT, or any other AI:** add `https://mcp.crabtalk.ai` as a custom MCP server.

The first time it connects, a CrabTalk page opens. Sign in and approve the connection. It starts with permission to read your apps, deploys, calls, usage and keys. Permission to change them is off until you turn it on.

## Try it

- Show me my MCP Apps on CrabTalk.
- Which AIs can act for my CrabTalk account?
- Find an MCP App I can make my own.

## What it connects to

The plugin holds one MCP server, `https://mcp.crabtalk.ai`, and six skills: one for using apps, and five for making them with the [`crab`](https://github.com/crabtalk/crabtalk) command. It has no hooks or scripts, and stores no credentials. You sign in with OAuth, and can remove the connection at any time at [crabtalk.ai/settings/access](https://crabtalk.ai/settings/access).

It works with a free CrabTalk account. Some apps other people share charge for each call, paid from a CrabTalk balance and limited by the budget you approve.

[Docs](https://crabtalk.ai/docs) · [Privacy](https://crabtalk.ai/privacy) · [Terms](https://crabtalk.ai/terms) · [Support](https://github.com/crabtalk/crabtalk/issues)

## The branches

Each AI installs from a branch of its own, which holds only the files that AI needs.

| Branch | For |
| --- | --- |
| [`claude`](https://github.com/crabtalk/plugins/tree/claude) | Claude Code, and Claude's plugin directory |
| [`codex`](https://github.com/crabtalk/plugins/tree/codex) | Codex |
| [`agy`](https://github.com/crabtalk/plugins/tree/agy) | Antigravity |
| [`grok`](https://github.com/crabtalk/plugins/tree/grok) | Grok Build and Cursor |
| [`chatgpt`](https://github.com/crabtalk/plugins/tree/chatgpt) | The ZIP for ChatGPT's directory. It connects to `https://mcp.crabtalk.ai/manage`, which uses and manages the person's own and their teams' apps, and nobody else's. It has no skills |

`main` holds this page, the update workflow, and two catalogs that point Claude Code (`.claude-plugin/`) and Codex (`.agents/`) to their branches.

## How it's updated

1. [crabtalk/crabtalk](https://github.com/crabtalk/crabtalk) makes a release, which starts the [update workflow](.github/workflows/update.yml) here.
2. The workflow puts that release's version on every branch, and its skills on every branch that has them.
3. People get the new version when they update the plugin.

To change a listing, a server address or a README, edit that AI's branch. To change a skill, edit it in [crabtalk/crabtalk](https://github.com/crabtalk/crabtalk/tree/main/skills), because each release replaces the copies here.

Pack ChatGPT's ZIP from its branch:

```sh
git fetch origin chatgpt
git archive --format=zip --output=chatgpt.zip origin/chatgpt
```

Send OpenAI a new one only when ChatGPT's listing, server address or logo changes, because each one needs another review. The tools the listing names have to match the server's, so don't rename or remove one while a version is in review. The reviewer's sign-in goes in the portal's form, never in the archive.

## License

[MIT](LICENSE)
