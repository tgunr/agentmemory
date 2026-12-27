---
type: FileRead
title: iMessage macOS integration skill reference
description: Read /Users/davec/.hermes/skills/apple/macos-integrations/references/imessage.md (lines 1-80 of 158)
resource: agentmemory://observation/obs_mu5p3rik_7fdb172d8633
tags: ["iMessage integration", "macOS Messages.app", "imsg CLI", "BlueBubbles Gateway", "Hermes skill reference", "fileread"]
timestamp: 2026-09-17T15:39:37.097369+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 4
confidence: 1
---
# Summary

Read the Hermes skill reference for macOS iMessage integration. The file documents the imsg CLI tool for sending and reading iMessage/SMS through Messages.app, including prerequisites, command examples, service options, and safety rules. A BlueBubbles gateway alternative is noted for programmatic access.

## Facts
- Documentation covers using `imsg` CLI to read/send iMessage/SMS via macOS Messages.app
- Installation: `brew install steipete/tap/imsg`; requires Messages.app signed in, Full Disk Access, and Automation permission
- Commands documented: `imsg chats`, `imsg history --chat-id`, `imsg send --to --text [--file] [--service]`, `imsg watch --chat-id`
- Service options: imessage, sms, auto (default)
- BlueBubbles Gateway integration referenced for programmatic access via `references/bluebubbles-troubleshooting.md`
- Rules: always confirm recipient/content before sending, never send to unknown numbers without approval, verify file paths before attaching
- Group chat management and bulk/mass messaging are not supported or require user confirmation

## Concepts
- iMessage integration
- macOS Messages.app
- imsg CLI
- BlueBubbles Gateway
- Hermes skill reference

## Files
- `/Users/davec/.hermes/skills/apple/macos-integrations/references/imessage.md`

_Importance: 4 · Confidence: 1_
