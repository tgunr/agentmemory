---
type: FileRead
title: Merge conflict in BlueBubbles webhook connection logic
description: Read bluebubbles.py lines 245-304 of 714
resource: agentmemory://observation/obs_mto4khsz_77c37f7cdfca
tags: ["Git merge conflict", "aiohttp webhook server", "BlueBubbles platform integration", "fileread"]
timestamp: 2026-09-05T08:32:40.736624+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 6
confidence: 1
---
# Summary

The agent read a section of bluebubbles.py containing an unresolved Git merge conflict in the connect() method. The conflict concerns whether the BlueBubbles webhook listener is conditionally started based on webhook_enabled (HEAD) or always started with plugin handler wiring (origin/main). This matters because it affects inbound event handling, webhook registration, and port collision avoidance in standalone send mode.

## Facts
- File: /Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py
- Lines 245-304 read; file is 714 lines total, 36257 bytes
- Git merge conflict markers present: <<<<<<< HEAD at line 256, ======= at line 286, >>>>>> origin/main at line 298
- HEAD branch conditionally starts webhook TCPSite only if self.webhook_enabled, then registers webhook
- origin/main branch always starts webhook TCPSite, registers webhook, and calls self._wire_plugin_handlers(None)
- Both branches have divergent disconnect() implementations after the conflict block
- aiohttp web.Application uses client_max_size=_WEBHOOK_MAX_BODY_BYTES to cap body size
- Webhook auth travels in query string because BlueBubbles cannot send custom headers

## Concepts
- Git merge conflict
- aiohttp webhook server
- BlueBubbles platform integration

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py`

_Importance: 6 · Confidence: 1_
