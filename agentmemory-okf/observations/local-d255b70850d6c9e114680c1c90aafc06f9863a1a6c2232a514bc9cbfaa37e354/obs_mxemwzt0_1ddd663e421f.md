---
type: discovery
title: Loaded voipms-sms skill documentation
description: Skill for sending/retrieving SMS via VoIP.ms API
resource: agentmemory://observation/obs_mxemwzt0_1ddd663e421f
tags: ["voipms-sms", "VoIP.ms API", "SMS sending", "skill documentation", "environment variable credentials", "discovery"]
timestamp: 2026-12-08T11:47:24.612227+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 2
confidence: 1
---
# Summary

The agent viewed the voipms-sms skill, learning how to send and retrieve SMS messages via the VoIP.ms API using two Python scripts. Key operational requirements were captured: DID/destination/message arguments for sending, optional DID/day filters for retrieval, and API credentials supplied via environment variables with a recommendation to use restricted sub-account credentials.

## Facts
- Skill name: voipms-sms, described as an OpenClaw skill for sending and retrieving SMS messages via the VoIP.ms API with no Bitwarden dependency
- Skill location: /Users/davec/.hermes/skills/voipms-sms, skill file voipms-sms/SKILL.md
- scripts/send_sms.py requires --did (source VoIP.ms number), --dst (destination phone number), and --message (SMS text)
- scripts/get_sms.py accepts optional --did (filter by source number) and optional --days (default 1, number of days back to fetch)
- Credentials are read from environment variables VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD
- Documentation recommends creating a sub-account/dedicated VoIP.ms API account with SMS-only permissions rather than using main admin credentials
- Readiness status is available; no missing required environment variables, commands, or credential files

## Concepts
- voipms-sms
- VoIP.ms API
- SMS sending
- skill documentation
- environment variable credentials

## Files
- `voipms-sms/SKILL.md`
- `/Users/davec/.hermes/skills/voipms-sms/scripts/send_sms.py`
- `/Users/davec/.hermes/skills/voipms-sms/scripts/get_sms.py`

_Importance: 2 · Confidence: 1_
