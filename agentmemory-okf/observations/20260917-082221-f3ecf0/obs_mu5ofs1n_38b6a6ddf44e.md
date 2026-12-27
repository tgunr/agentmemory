---
type: Search
title: Viewed macos-integrations iMessage skill reference
description: references/imessage.md
resource: agentmemory://observation/obs_mu5ofs1n_38b6a6ddf44e
tags: ["iMessage", "macOS Messages.app", "imsg CLI", "BlueBubbles gateway", "search"]
timestamp: 2026-09-17T15:20:58.040187+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 3
confidence: 1
---
# Summary

The agent viewed the macos-integrations skill reference documenting iMessage/SMS operations via the imsg CLI on macOS. It covers prerequisites, chat listing, history viewing, sending with attachments, watching for new messages, service options, and safety rules. A BlueBubbles gateway integration is also referenced for programmatic access.

## Facts
- Skill name: macos-integrations; file: references/imessage.md
- Tool: imsg CLI (brew install steipete/tap/imsg) for reading/sending iMessage/SMS via macOS Messages.app
- Prerequisites: macOS with Messages.app signed in, Full Disk Access, Automation permission
- Commands documented: imsg chats, imsg history (--chat-id, --limit, --attachments, --json), imsg send (--to, --text, --file, --service), imsg watch
- Service options: imessage, sms, auto
- BlueBubbles gateway troubleshooting referenced in references/bluebubbles-troubleshooting.md
- Safety rules: confirm recipient and content before sending, never send to unknown numbers without approval, verify attachment paths, rate-limit

## Concepts
- iMessage
- macOS Messages.app
- imsg CLI
- BlueBubbles gateway

## Files
- `references/imessage.md`

_Importance: 3 · Confidence: 1_
