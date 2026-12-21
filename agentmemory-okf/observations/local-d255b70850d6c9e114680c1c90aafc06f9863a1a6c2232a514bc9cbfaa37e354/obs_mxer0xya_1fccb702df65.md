---
type: Observation
title: VoIP.ms SMS skill documentation viewed
description: skill_view for voipms-sms: send/retrieve SMS and DID settings
resource: agentmemory://observation/obs_mxer0xya_1fccb702df65
tags: ["VoIP.ms API", "SMS send/receive", "Environment variable credentials", "HTTP User-Agent header", "sms_available vs sms_enabled", "observation"]
timestamp: 2026-12-08T13:42:27.298208+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

Viewed the voipms-sms skill documentation detailing how to send and retrieve SMS via the VoIP.ms REST API, including required scripts, environment variable credentials, API endpoint, and critical pitfalls such as User-Agent requirements, HTTP 200 with invalid credentials, and the sms_available vs sms_enabled distinction.

## Facts
- Tool: skill_view, skill name: voipms-sms, description: VoIP.ms API - SMS send/receive and DID settings.
- Scripts: scripts/send_sms.py (--did, --dst, --message) and scripts/get_sms.py (--did optional, --days default 1).
- Required env vars: VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD; use a sub-account with only SMS permissions.
- API endpoint: https://voip.ms/api/v1/rest.php with params api_username, api_password, method, content_type=json.
- VoIP.ms requires a browser User-Agent (e.g., Mozilla/5.0); default Python urllib UA gets HTTP 403.
- Bad credentials return HTTP 200 with JSON status "invalid_credentials"; inspect JSON status field, not just HTTP code.
- sms_available means capable, sms_enabled means service is actually on; answer "can this number text?" from sms_enabled.
- Credentials found in Apple Notes note titled "voip.ms" via Apple Notes MCP tool.

## Concepts
- VoIP.ms API
- SMS send/receive
- Environment variable credentials
- HTTP User-Agent header
- sms_available vs sms_enabled

## Files
- `scripts/send_sms.py`
- `scripts/get_sms.py`
- `references/voipms-api.md`

_Importance: 5 · Confidence: 1_
