---
type: FileRead
title: Inspect tools/send_message_tool.py implementation
description: Git show command to examine tool logic and schema
resource: agentmemory://observation/obs_mto4mfix_d8246e5e3c49
tags: ["cross-channel messaging", "lazy loading", "PEP 562", "plugin architecture", "media attachment protocol", "fileread"]
timestamp: 2026-09-05T08:34:11.094007+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 5
confidence: 1
---
# Summary

The user inspected the source code of the `send_message_tool.py` using git show. This reveals the tool's capabilities, its schema for media handling and reactions, and the security design choice to prevent the agent from calling it directly.

## Facts
- The tool supports 'send', 'list', 'react', and 'unreact' actions.
- It handles media attachments using a 'MEDIA:<local_path>' prefix in the message text.
- The `send_message` function is intentionally NOT registered as an agent-callable model tool to prevent autonomous cross-platform messaging.
- Implementation relies on various platform senders (Slack, Bluebubbles, Matrix, Telegram, etc.) imported from `tools.send_message_senders`.
- Uses PEP 562 `__getattr__` for lazy plugin compatibility to avoid circular imports.

## Concepts
- cross-channel messaging
- lazy loading
- PEP 562
- plugin architecture
- media attachment protocol

## Files
- `tools/send_message_tool.py`

_Importance: 5 · Confidence: 1_
