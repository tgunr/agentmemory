---
type: FileRead
title: VoIP.ms SMS skill viewed via skill_view
description: OpenClaw skill for SMS via VoIP.ms API, no Bitwarden dependency
resource: agentmemory://observation/obs_mxemh5vj_c2ddf293b5ea
tags: ["VoIP.ms API", "OpenClaw skill", "SMS sending and retrieval", "fileread"]
timestamp: 2026-12-08T11:35:05.983126+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

The agent viewed the voipms-sms skill documentation, which defines two Python scripts for sending and retrieving SMS messages through the VoIP.ms API. The skill is immediately available and requires only two environment variables for API authentication, with a recommendation to use a dedicated SMS-only sub-account rather than admin credentials.

## Facts
- Skill name: voipms-sms, path: /Users/davec/.hermes/skills/voipms-sms/SKILL.md
- Skill provides send_sms.py (--did, --dst, --message) and get_sms.py (--did optional, --days default 1)
- Required credentials: VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD environment variables
- Readiness: available, setup_needed false, no missing credentials or commands
- Tool call succeeded in 311ms, task_id local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354

## Concepts
- VoIP.ms API
- OpenClaw skill
- SMS sending and retrieval

## Files
- `/Users/davec/.hermes/skills/voipms-sms/SKILL.md`
- `scripts/send_sms.py`
- `scripts/get_sms.py`

_Importance: 4 · Confidence: 1_
