---
type: FileRead
title: BlueBubbles platform adapter read reveals git merge conflict
description: Read lines 110-159 of bluebubbles.py (offset 110)
resource: agentmemory://observation/obs_mto4kgwd_21874af5f81c
tags: ["Git merge conflict", "BlueBubbles platform adapter", "webhook configuration", "Python class __init__", "fileread"]
timestamp: 2026-09-05T08:32:39.551703+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 4
confidence: 1
---
# Summary

The agent read a section of the BlueBubbles platform adapter Python file and discovered an unresolved git merge conflict in the constructor's webhook configuration. The conflict contrasts a detailed HEAD implementation (with webhook_enabled logic and port-collision guards) against a simpler origin/main version using _setting() helpers. This needs resolution before the code can function correctly.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py
- File size: 36257 bytes, total lines: 714
- Content read: lines 110-159, truncated (hint: use offset=160 to continue)
- Unresolved git merge conflict in __init__ webhook config (lines 118-149) between HEAD and origin/main
- HEAD branch: explicit webhook_enabled bool parsing with comments about avoiding Errno 48 port collision in standalone/cron sends
- origin/main branch: uses _setting() helper for webhook_host, webhook_port, webhook_path
- MAX_MESSAGE_LENGTH = MAX_TEXT_LENGTH; splits_long_messages = True
- Other init fields: send_read_receipts, require_mention, mention_patterns, httpx.AsyncClient, _runner, _private_api_enabled

## Concepts
- Git merge conflict
- BlueBubbles platform adapter
- webhook configuration
- Python class __init__

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py`

_Importance: 4 · Confidence: 1_
