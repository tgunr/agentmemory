---
type: file_write
title: Created VoIP.ms SMS API reference skill
description: Skill write to references/voipms-api.md with API notes and advisory lint warnings
resource: agentmemory://observation/obs_mxemxgrf_b99ff0dce909
tags: ["VoIP.ms REST API", "SMS gateway", "DID management", "webhook callback", "skill_manage", "Hermes skill lint conventions", "file_write"]
timestamp: 2026-12-08T11:47:46.587229+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

The agent created a VoIP.ms SMS API reference skill capturing endpoint authentication, common methods, response handling, and inbound SMS routing options. The write succeeded but returned advisory authoring-convention findings that should be patched to match Hermes skill standards.

## Facts
- Wrote a skill named voipms-sms to references/voipms-api.md via skill_manage write_file; the write succeeded.
- Documents a single VoIP.ms REST endpoint at https://voip.ms/api/v1/rest.php using GET with api_username, api_password, method, content_type=json, and method-specific params; requests must send User-Agent Mozilla/5.0 or receive HTTP 403.
- Key methods: getBalance returns balance.current_balance; getDIDsInfo returns per-DID records; setSMS enables/disables and routes inbound SMS; getSMS retrieves received messages for a date range; sendSMS sends outbound messages; setDIDInfo updates DID routing and settings.
- Responses are JSON with a status field; invalid_credentials can return HTTP 200, so check status rather than HTTP code; malformed parameters return invalid_did or argument errors.
- Inbound SMS delivery options include email via sms_email and sms_email_enabled, forward via sms_forward and sms_forward_enabled, webhook callback via sms_url_callback and sms_url_callback_enabled, and SIP account via sms_sipaccount and sms_sipaccount_enabled.
- US A2P and 10DLC brand or campaign registration restrictions apply to sending; receiving is unaffected.
- Advisory lint warnings: description is 101 chars versus 60 shown, frontmatter missing version, author, license, and metadata.hermes.tags/related_skills, and there is no ## When to Use section; skill_manage patch can fix these to match Hermes skill standards.

## Concepts
- VoIP.ms REST API
- SMS gateway
- DID management
- webhook callback
- skill_manage
- Hermes skill lint conventions

## Files
- `references/voipms-api.md`

_Importance: 5 · Confidence: 1_
