---
type: FileRead
title: Read BlueBubblesAdapter implementation from origin/main
description: Inspecting gateway/platforms/bluebubbles.py lines 100-520 via git show
resource: agentmemory://observation/obs_mto4mij1_f879eb44e53c
tags: ["BlueBubbles adapter", "platform adapter", "webhook handling", "aiohttp", "httpx AsyncClient", "mention patterns", "config extra with env fallback", "message chunking", "fileread"]
timestamp: 2026-09-05T08:34:14.982509+00:00
source: agentmemory
session_id: 20260905_033035_3be267
importance: 3
confidence: 1
---
# Summary

The agent inspected the BlueBubbles platform adapter on origin/main to understand its configuration, webhook handling, and authenticated REST API helpers. The adapter supports chunked message sending but not editing, and resolves webhook host/port/path plus mention/require-mention settings from config extra with environment variable fallbacks. API calls are built by injecting the password as a query parameter, and mention patterns are compiled and stripped only at the start of message text.

## Facts
- Read file content from git ref origin/main at path gateway/platforms/bluebubbles.py, lines 100-520
- Module-level helper _ok() returns an aiohttp web.Response(text="ok") for webhook events accepted but ignored
- BlueBubblesAdapter subclasses BasePlatformAdapter; platform = Platform.BLUEBUBBLES; SUPPORTS_MESSAGE_EDITING = False; MAX_MESSAGE_LENGTH = MAX_TEXT_LENGTH; splits_long_messages = True (send() chunks via truncate_message)
- Config resolved in __init__ from config.extra with env fallbacks: server_url (BLUEBUBBLES_SERVER_URL), password via scoped secret BLUEBUBBLES_PASSWORD, webhook_host (BLUEBUBBLES_WEBHOOK_HOST, DEFAULT_WEBHOOK_HOST), webhook_port (BLUEBUBBLES_WEBHOOK_PORT, DEFAULT_WEBHOOK_PORT), webhook_path (BLUEBUBBLES_WEBHOOK_PATH, DEFAULT_WEBHOOK_PATH, normalized to leading slash)
- send_read_receipts defaults True; require_mention resolved from extra then BLUEBUBBLES_REQUIRE_MENTION, parsed via TRUTHY_STRINGS; mention_patterns from extra then BLUEBUBBLES_MENTION_PATTERNS compiled with compile_mention_patterns and DEFAULT_MENTION_PATTERNS
- Internal state: httpx.AsyncClient client, _runner, _private_api_enabled (Optional[bool]), _helper_connected, OrderedDict _guid_cache
- _api_url(path) appends password query param using quote(self.password, safe='') and chooses '&' or '?' based on existing query string
- _clean_mention_text strips only a leading wake word via pattern.match, to avoid deleting ordinary words later in the prompt
- _api_json performs authenticated request, calls raise_for_status(), returns decoded JSON; wrapped by _api_get, _api_post, _post_message
- Output was truncated mid-definition of _post_message

## Concepts
- BlueBubbles adapter
- platform adapter
- webhook handling
- aiohttp
- httpx AsyncClient
- mention patterns
- config extra with env fallback
- message chunking

## Files
- `gateway/platforms/bluebubbles.py`

_Importance: 3 · Confidence: 1_
