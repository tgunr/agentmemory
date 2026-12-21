---
type: file_edit
title: voipms-sms skill patched with VoIP.ms SMS integration notes
description: skill_manage applied one patch operation to voipms-sms skill
resource: agentmemory://observation/obs_mxer1a8r_225b8d9db219
tags: ["VoIP.ms SMS API", "skill patch", "API rate limiting", "DID verification", "SIP sub-account credentials", "file_edit"]
timestamp: 2026-12-08T13:42:43.227536+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A patch operation was applied to the voipms-sms skill via skill_manage, replacing a single DID verification bullet with comprehensive notes about VoIP.ms SMS API quirks. The update documents parameter name differences between setSMS and getDIDsInfo, rate limiting behavior, forwarding persistence workarounds, self-texting restrictions, POP server selection for apps/trunks, and iOS SIP credential authentication.

## Facts
- skill_manage executed patch action on skill named "voipms-sms"; tool_call_id call_802307dbd07c98e11fb6ecb9, task_id 5aa1f438-9dae-4602-acb0-9b49c5294392
- Patch replaced old DID verification note with expanded guidance covering setSMS param name mismatches (email_address/email_enabled vs sms_email/sms_email_enabled), ~1/minute SMS rate limit with sms_wait_message response, sms_forward_enabled persistence issues, 10-digit forwarding number requirement, comma-separated email addresses, invalid_dst for self-texting, POP server options by region, and iOS app SIP sub-account authentication
- Tool reported success: operations_applied 1, duration 42ms, status ok, no error

## Concepts
- VoIP.ms SMS API
- skill patch
- API rate limiting
- DID verification
- SIP sub-account credentials

_Importance: 5 · Confidence: 1_
