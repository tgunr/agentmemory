---
type: Search
title: VoIP.ms setSMS API documentation discovered via web search
description: Searched for voip.ms API setSMS invalid_email sms_sipaccount error
resource: agentmemory://observation/obs_mxes1ixh_6f2fc1fbdbd2
tags: ["VoIP.ms API", "setSMS", "SMS/MMS REST API", "webhook callback", "API documentation", "search"]
timestamp: 2026-12-08T14:10:54.101083+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A web search was performed to investigate VoIP.ms setSMS API errors involving invalid_email and sms_sipaccount. The search returned a developer guide gist documenting the VoIP.ms SMS/MMS REST API, including the full setSMS parameter list, authentication requirements, base URL, and request/response examples. This provides reference material for integrating SMS delivery and troubleshooting the specific error scenario.

## Facts
- Tool: web_search, query: voip.ms API setSMS "invalid_email" sms_sipaccount error
- Status: ok, duration 632ms, no error
- Result: GitHub gist by dansleboby (e894efb2b8dba33bd0f8ef2c0b21ca1d) titled "VOIP.MS - Docs · GitHub"
- Base URL: voip.ms/api/v1/rest.php, authentication via api_username and api_password
- setSMS method parameters include did, enable, email_address, sms_forward, url_callback, smpp_url, sms_sipaccount, sms_sipaccount_enabled, dialmode
- setSMS request example: method=setSMS&did=5551234567&enable=1&url_callback_enable=1&url_callback=myapp.com/sms/inbound?to={TO}&from={FROM}&message={MESSAGE}
- Response structure includes status field, e.g. { "status": "success" }

## Concepts
- VoIP.ms API
- setSMS
- SMS/MMS REST API
- webhook callback
- API documentation

## Files
- `https://gist.github.com/dansleboby/e894efb2b8dba33bd0f8ef2c0b21ca1d`

_Importance: 5 · Confidence: 1_
