---
type: FileRead
title: Read BlueBubbles platform adapter class definition
description: Lines 155-235 of bluebubbles.py showing adapter init, API helpers, and mention pattern handling
resource: agentmemory://observation/obs_mtbl33jf_e3a5c2c527db
tags: ["Platform adapter pattern", "BlueBubbles adapter", "Mention pattern compilation", "Webhook configuration", "fileread"]
timestamp: 2026-08-27T13:54:02.280913+00:00
source: agentmemory
session_id: 20260827_084720_f2ff44
importance: 4
confidence: 1
---
# Summary

Read the BlueBubblesAdapter implementation to understand platform integration, including configuration loading from config/env, API URL construction with password authentication, and mention pattern matching for wake words in group messages.

## Facts
- BlueBubblesAdapter extends BasePlatformAdapter with platform = Platform.BLUEBUBBLES
- SUPPORTS_MESSAGE_EDITING = False, MAX_MESSAGE_LENGTH = MAX_TEXT_LENGTH, splits_long_messages = True
- __init__ reads config/env for server_url, password, webhook_host, webhook_port, webhook_path, send_read_receipts, require_mention, mention_patterns
- _api_url appends password as query parameter to server URL
- Uses httpx.AsyncClient; maintains _guid_cache OrderedDict and _helper_connected flag
- Mention pattern compilation supports config list, env JSON string, or comma/newline-separated values with Hermes defaults

## Concepts
- Platform adapter pattern
- BlueBubbles adapter
- Mention pattern compilation
- Webhook configuration

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/platforms/bluebubbles.py`

_Importance: 4 · Confidence: 1_
