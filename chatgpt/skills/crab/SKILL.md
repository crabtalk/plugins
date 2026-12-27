---
name: crab
description: See and manage the MCP Apps a person has on CrabTalk, and find a public one and remix it.
---

# CrabTalk

CrabTalk hosts MCP Apps: small apps that open in a chat and that all of a person's AIs can share. The connected CrabTalk tools show and manage them. They never run an app. An app's address is `owner/name`, and its page is `https://crabtalk.ai/{owner}/{name}`.

## In the chat

- To show someone their apps, use `show_apps`. For one app, use `show_app` with its address. For who can act for their account, use `show_connections`. The person sees each as a page, so add only what they asked beyond it.
- To find something out yourself, use `services` for their apps, `inspect` for what one app does, and `status` for which account is connected and what this connection may do.
- When CrabTalk itself fails, is unclear or is missing something, offer to tell its team with `send_feedback`. Say what happened and what was tried, in plain text, and leave out secrets and personal data. Nobody replies to it.
- When a tool is refused for a missing permission, name the permission and say that the person can change it at `https://crabtalk.ai/settings/access`.

## Getting an app

1. Find a public app with `search`, then read it with `inspect`.
2. Agree with the person on the app and a name for it, and ask for any value it needs. Never ask for a password, token or key in the chat.
3. Start their copy with `remix`, giving `image` as the app's address and `service` as the new name. It is private unless they ask to share it.
4. Give the person the returned `url`. Nothing goes online until they approve it there.

## Using or making an app

This plugin can't run an app or make one from scratch. Say so, and give the app's page, or `https://crabtalk.ai` for making one.

## What this plugin doesn't do

It doesn't change who an app is shared with, reveal stored secrets, or change a plan or billing. Say so, and give the app's page or `https://crabtalk.ai/settings`.

Report only what a tool returned. Never make up an app, a tool or a result.
