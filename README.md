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

## In this repository

`main` is the source. What people install is a branch for each client, which holds the client's own folder, everything in `shared/` and the license. GitHub builds the branches from `main` on each push, so change nothing on them.

| Path | For |
| --- | --- |
| `shared/` | What every branch holds: the skills, the logo and the README. The skills are built from [crabtalk/crabtalk](https://github.com/crabtalk/crabtalk/tree/main/skills), so change a skill there |
| `claude/`, `codex/`, `agy/`, `grok/` | The listing and server address for Claude, Codex, Antigravity, and Grok and Cursor |
| `.claude-plugin/`, `.agents/` | The catalogs that point Claude Code and Codex to their branches |
| `chatgpt/` | The listing and server in the ZIP for ChatGPT's directory. It connects to `https://mcp.crabtalk.ai/manage`, which uses and manages the person's own and their teams' apps, and nobody else's |

Each release of crabtalk/crabtalk updates `shared/skills/` and every listing's version here, and opens a pull request. To do it by hand, check out the release there and run these from its folder, with this repository beside it:

```sh
scripts/plugins ../plugins
scripts/chatgpt ../plugins
```

The first makes the update, and checks it with `claude`, `agy` and `grok` where they are installed. The second packs `chatgpt.zip`.

Send OpenAI a new `chatgpt.zip` only when ChatGPT's listing changes, because each one needs another review. The tools the listing names have to match the server's, so don't rename or remove one while a version is in review. The reviewer's sign-in goes in the portal's form, never in the archive.

## License

[MIT](LICENSE)
