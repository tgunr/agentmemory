---
type: FileRead
title: iMessage integration reference loaded
description: Skill reference for sending and reading iMessage/SMS via macOS Messages.app
resource: agentmemory://observation/obs_mu5p2wve_b7503da05d1b
tags: ["iMessage", "macOS Messages.app", "imsg CLI", "BlueBubbles gateway", "SMS", "Full Disk Access", "Automation permission", "command-line messaging", "fileread"]
timestamp: 2026-09-17T15:38:57.384093+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

The agent loaded the macOS integrations skill reference for iMessage, which documents the `imsg` CLI for reading chat history and sending messages or SMS from the terminal. The guidance includes prerequisite permissions, command examples, safety rules for confirming recipients, and pointers to BlueBubbles troubleshooting. This matters because safe and correct messaging requires explicit confirmation and proper macOS access permissions.

## Facts
- iMessage and SMS are read/sent through macOS Messages.app using the `imsg` CLI.
- Install with `brew install steipete/tap/imsg`; requires macOS with Messages.app signed in, Full Disk Access for the terminal, and Automation permission for Messages.app.
- Listing chats: `imsg chats --limit 10 --json`; history: `imsg history --chat-id 1 --limit 20 --json` (optional `--attachments`).
- Sending: `imsg send --to "+14155551212" --text "Hello!"`, with optional `--file` for attachments and `--service imessage|sms|auto` to force iMessage, force SMS, or let Messages.app decide.
- Live monitoring: `imsg watch --chat-id 1 --attachments`.
- Rules: always confirm recipient and message content, never send to unknown numbers without explicit approval, verify attachment paths exist, and avoid spam/rate-limit messaging.
- BlueBubbles gateway troubleshooting is documented in `references/bluebubbles-troubleshooting.md`, covering `helper_connected: false`, 30-second send timeouts, API endpoint testing, and payload format.
- Do not use for Telegram/Discord/Slack/WhatsApp; group chat membership management and bulk/mass messaging are unsupported or require explicit user confirmation.

## Concepts
- iMessage
- macOS Messages.app
- imsg CLI
- BlueBubbles gateway
- SMS
- Full Disk Access
- Automation permission
- command-line messaging

## Files
- `references/imessage.md`
- `/Users/davec/.hermes/skills/apple/macos-integrations/references/imessage.md`

_Importance: 2 · Confidence: 1_
