# CrabTalk plugins

The plugins that add [CrabTalk](https://crabtalk.ai) to AI apps, one folder for each directory they are submitted to.

| Folder | For | Connects to |
| --- | --- | --- |
| [`chatgpt`](chatgpt) | ChatGPT | `https://mcp.crabtalk.ai/manage` |
| [`grok`](grok) | Grok, Grok Bot and Cursor | `https://mcp.crabtalk.ai` |
| [`antigravity`](antigravity) | Google Antigravity | `https://mcp.crabtalk.ai` |

Claude's directory takes the address `https://mcp.crabtalk.ai` itself, so it has no folder.

`https://mcp.crabtalk.ai` can use a person's apps. `/manage` shows and manages them, and can't run them.

## Changing a plugin

- The skill in `grok` and the one in `antigravity` are the same file. Change both.
- Check a folder before submitting it: `agy plugin validate --strict antigravity`, `grok plugin validate grok`.
- The skills for building apps are in [crabtalk/crabtalk](https://github.com/crabtalk/crabtalk/tree/main/skills).

## ChatGPT's archive

```sh
cd chatgpt && zip -r ../crabtalk.zip .codex-plugin .mcp.json assets skills -x "*.DS_Store"
```

- The tools the listing names have to match the server's. Don't rename or remove one while a version is in review.
- A change to the listing or the skill needs a new version number, a new archive and another review.
- The reviewer's sign-in goes in the portal's form, never in the archive.

## License

[MIT](LICENSE)
