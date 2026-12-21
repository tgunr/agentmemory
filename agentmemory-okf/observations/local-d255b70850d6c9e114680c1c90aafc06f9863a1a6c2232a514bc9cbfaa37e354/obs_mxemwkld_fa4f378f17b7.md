---
type: CommandRun
title: VoIP.ms API check: balance and DID 7269991835 configuration
description: Ran /tmp/voipms_check.py with credentials to inspect account balance and DID record
resource: agentmemory://observation/obs_mxemwkld_fa4f378f17b7
tags: ["VoIP.ms API", "DID provisioning", "failover routing", "SIP account routing", "FreePBX", "ring group", "account balance check", "phone number management", "commandrun"]
timestamp: 2026-12-08T11:47:04.897528+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A Python script queried the VoIP.ms API and successfully returned the account balance and the full configuration record for the single DID 7269991835. The DID is routed to a FreePBX SIP account (account:581289_fpbx) with unreachable failover to a ring group (grp:151044); SMS/MMS are available but disabled, and billing renews 2027-01-01. This confirms current provisioning state and that failover depends on group 151044.

## Facts
- Command exit code 0; duration ~5.15s; no error
- Current account balance: 10.866900
- Account has exactly 1 DID: 7269991835 (description "SANANTONIO, TX")
- DID routing: account:581289_fpbx; failover_unreachable: grp:151044; failover_busy and failover_noanswer both none:
- DID settings: voicemail 0, POP 31, dialtime 30, CNAM 0, E911 0, record_calls 0, callerid_prefix empty, inbound_dialing_mode 0, dialmode 0
- DID billing: billing_type 1, order_date 2026-11-02 17:12:36, next_billing 2027-01-01, reseller_account 0, reseller_minute 0.00000000
- SMS: sms_available 1 but sms_enabled 0; mms_available 1; sms/email/forward/URL callback/webhook all disabled/empty; webhook_enabled 0; smpp_enabled 0
- Transcription disabled (transcribe 0); transcribe locale/email empty
- Script reads VoIP.ms API credentials from environment variables (secret redacted)

## Concepts
- VoIP.ms API
- DID provisioning
- failover routing
- SIP account routing
- FreePBX
- ring group
- account balance check
- phone number management

## Files
- `/tmp/voipms_check.py`

_Importance: 4 · Confidence: 1_
