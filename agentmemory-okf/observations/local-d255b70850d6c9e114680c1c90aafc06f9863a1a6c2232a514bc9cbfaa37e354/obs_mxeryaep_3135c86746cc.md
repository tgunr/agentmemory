---
type: CommandRun
title: VoIP.ms SMS configuration via API script
description: Python heredoc set SMS on DID 7269991835, setSMS returned invalid_email
resource: agentmemory://observation/obs_mxeryaep_3135c86746cc
tags: ["VoIP.ms API", "SMS provisioning", "REST API", "heredoc script execution", "commandrun"]
timestamp: 2026-12-08T14:08:23.089705+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script ran through the terminal using a heredoc to call the VoIP.ms API and configure SMS on DID 7269991835. The setSMS call returned an invalid_email error, but getDIDsInfo confirms SMS is enabled with email forwarding active and SIP account 581289 disabled. The command was flagged for script execution but auto-approved by a previously saved user approval.

## Facts
- DID 7269991835 SMS configured via VoIP.ms REST API using environment credentials VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD
- setSMS call with enable=1, sms_sipaccount=581289_iphone, sms_sipaccount_enabled=1 returned invalid_email error
- Current DID state: sms_enabled=1, sms_sipaccount=581289, sms_sipaccount_enabled=0, sms_forward_enabled=1, sms_email_enabled=1
- Script executed in 15886ms, exit code 0, auto-approved via saved always approval for heredoc script execution

## Concepts
- VoIP.ms API
- SMS provisioning
- REST API
- heredoc script execution

_Importance: 5 · Confidence: 1_
