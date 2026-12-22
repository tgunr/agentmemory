---
type: CommandRun
title: VoIP.ms SMS configuration via API returned invalid_email
description: Python script set SMS sip account for DID 7269991835
resource: agentmemory://observation/obs_mxes59r3_9c48f7ecb48c
tags: ["VoIP.ms API", "SMS configuration", "REST API authentication", "commandrun"]
timestamp: 2026-12-08T14:13:48.831852+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A Python script executed through the terminal called the VoIP.ms REST API to configure SMS for DID 7269991835, trying sip account values "iphone" and "581289_iphone". Both setSMS requests were rejected with "invalid_email", leaving the actual sms_sipaccount as "581289" with SMS disabled. The run took about 149 seconds including a 65-second pause between attempts and completed with exit code 0.

## Facts
- Tool: terminal, command ran a Python heredoc script against https://voip.ms/api/v1/rest.php
- API username provided via VOIPMS_API_USERNAME env var; password via VOIPMS_API_PASSWORD (redacted)
- Target DID: 7269991835; methods called: setSMS and getDIDsInfo
- Attempted sms_sipaccount values: "iphone" and "581289_iphone"
- Both setSMS calls returned status "invalid_email" with message "This is not a valid email or email is already in database"
- Final state after both attempts: sms_sipaccount="581289", sms_sipaccount_enabled="0" (unchanged)
- Duration: 148884 ms (~149 seconds), exit code 0, no error
- Command was auto-approved after being flagged for script execution via heredoc

## Concepts
- VoIP.ms API
- SMS configuration
- REST API authentication

_Importance: 4 · Confidence: 1_
