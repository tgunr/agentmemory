---
type: CommandRun
title: VoIP.ms SMS configuration via API returned invalid_email error
description: Python heredoc calling voip.ms REST API to set SMS on DID 7269991835
resource: agentmemory://observation/obs_mxes0xz9_9c8c282924ce
tags: ["voip.ms API", "SMS configuration", "DID management", "gestion DID", "commandrun"]
timestamp: 2026-12-08T14:10:26.949189+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script used the voip.ms REST API to enable SMS settings on DID 7269991835. The setSMS call failed with an invalid_email error, but the subsequent getDIDsInfo shows SMS is enabled with email forwarding to alan@carltontc.com and davec@carltontc.com, and SMS forwarding to 9364420811, while the SIP account 581289 remains disabled.

## Facts
- Command ran for 86730ms (included sleep 65), exit code 0, no error
- API credentials were passed via environment variables; password redacted as VOIPMS_API_[REDACTED_SECRET]
- setSMS method returned status invalid_email: "This is not a valid email or email is already in database"
- getDIDsInfo current state: sms_enabled=1, sms_sipaccount=581289, sms_sipaccount_enabled=0, sms_forward=9364420811, sms_forward_enabled=1, sms_email=alan@carltontc.com,davec@carltontc.com, sms_email_enabled=1
- Command was flagged for script execution via heredoc and auto-approved by a saved 'always' approval

## Concepts
- voip.ms API
- SMS configuration
- DID management
- gestion DID

## Files
- `none`

_Importance: 5 · Confidence: 1_
