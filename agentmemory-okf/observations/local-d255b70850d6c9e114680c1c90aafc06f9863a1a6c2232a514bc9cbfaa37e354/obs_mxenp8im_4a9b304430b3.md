---
type: CommandRun
title: VoIP.ms SMS routing script executed via terminal
description: Python script /tmp/voipms_smsroute2.py called VoIP.ms setSMS API
resource: agentmemory://observation/obs_mxenp8im_4a9b304430b3
tags: ["VoIP.ms API", "setSMS SMS routing", "Python script execution", "API rate limiting / cooldown", "commandrun"]
timestamp: 2026-12-08T12:09:22.270823+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A terminal command ran /tmp/voipms_smsroute2.py against the VoIP.ms API with API credentials to configure SMS settings. Two setSMS calls were made; one indicated the DID SMS state requires a cooldown wait, and the other rejected an invalid email enable flag. The script exited successfully with code 0 after roughly 12.5 seconds, showing SMS forwarding set to 9364420811 while email forwarding remains disabled.

## Facts
- Command: VOIPMS_API_USERNAME='davec@polymicro.net' VOIPMS_API_[REDACTED_SECRET] python3 /tmp/voipms_smsroute2.py, timeout 120s
- Exit code 0, no error, duration 12498ms
- setSMS flags='1' returned sms_wait_message: SMS was not (Enabled/Disabled) for this DID, please wait a minute
- setSMS flags='true' returned invalid_email_enable: not a valid email enable value
- State: sms_enabled=1, sms_forward=9364420811, sms_forward_enabled=0, sms_email empty, sms_email_enabled=0

## Concepts
- VoIP.ms API
- setSMS SMS routing
- Python script execution
- API rate limiting / cooldown

## Files
- `/tmp/voipms_smsroute2.py`

_Importance: 5 · Confidence: 1_
