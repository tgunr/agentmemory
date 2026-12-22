---
type: CommandRun
title: Fetched VoIP.ms REST API docs and inspected setSMS endpoint
description: terminal curl + grep on VoIP.ms gist documentation
resource: agentmemory://observation/obs_mxeryoab_bd38fd8dd15f
tags: ["VoIP.ms REST API", "setSMS", "SMS webhook / URL callback", "API documentation lookup", "commandrun"]
timestamp: 2026-12-08T14:08:41.075229+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to download VoIP.ms REST API documentation from a public gist and extract the setSMS section. Retrieved parameter details for enabling/disabling SMS on a DID, configuring webhooks/URL callbacks for inbound SMS, and noted the 1-minute cooldown requirement after SMS state changes. This informs SMS integration design for the VoIP.ms API.

## Facts
- Command: curl -sL https://gist.githubusercontent.com/dansleboby/e894efb2b8dba33bd0f8ef2c0b21ca1d/raw | grep -n -A 30 -i "setSMS" | head -80
- Tool: terminal, status: ok, duration_ms: 537, no error
- setSMS enables/disables SMS on a DID and configures delivery (email, forwarding, webhook, callback, SMPP, SIP account)
- Required setSMS parameters: did, enable; optional include email_enabled, sms_forward_enable, url_callback_enable, webhook_enable, dialmode, smpp_enabled, sms_sipaccount_enabled
- Example URL callback: https://myapp.com/sms/inbound?to={TO}&from={FROM}&message={MESSAGE}
- Important: wait at least 1 minute after enabling/disabling SMS; calling too quickly returns sms_wait_message
- getSMS endpoint documented immediately after setSMS for retrieving SMS messages with filters

## Concepts
- VoIP.ms REST API
- setSMS
- SMS webhook / URL callback
- API documentation lookup

## Files
- `https://gist.githubusercontent.com/dansleboby/e894efb2b8dba33bd0f8ef2c0b21ca1d/raw`

_Importance: 4 · Confidence: 1_
