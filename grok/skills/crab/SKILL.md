---
name: crab
description: Use, see and manage the MCP Apps a person has on CrabTalk, and find a public one and remix it.
---

# CrabTalk

CrabTalk hosts MCP Apps: small apps that all of a person's AIs can share. An app's address is `owner/name`, and its page is `https://crabtalk.ai/{owner}/{name}`.

## Using an app

1. Find it: `services` lists the person's apps, and `search` finds public ones.
2. Read it with `inspect` before the first use: its README, its tools, what each takes and what it costs.
3. Run a tool that only reads with `query`, and any other with `call`. Both take `service`, `tool` and `input`. Ask first when a tool changes, sends or spends something.
4. Answer from what the tool returned. When it returns a link to approve, give the person the link.

## Showing the account

- `show_apps`: their apps, and deploys waiting for approval.
- `show_app`: one app, how much it is used and who can use it.
- `show_plan`: the calls left this month.
- `show_connections`: the AIs and computers that can act for the account.

Where the chat draws these as pages, add only what the person asked beyond them. `status` says which account is connected and what this connection may do.

## Getting an app

1. Find a public app with `search`, then read it with `inspect`.
2. Agree with the person on the app and a name for it. Never ask for a password, token or key in the chat.
3. Start their copy with `remix`, giving `image` as the app's address and `service` as the new name. It is private unless they ask to share it.
4. Give the person the returned `url`. Nothing goes online until they approve it there.

To make a new app, or change one's code, the steps are at `https://crabtalk.ai/llms.txt`.

## When something fails

- When a tool is refused for a missing permission, name the permission and say that the person can change it at `https://crabtalk.ai/settings/access`.
- When CrabTalk itself fails, is unclear or is missing something, offer to tell its team: `call` with service `crabtalk/feedback`, tool `send` and input `{"text": "what happened and what was tried"}`. Leave out secrets and personal data. Nobody replies to it.

Report only what a tool returned. Never make up an app, a tool or a result.
