---
type: discovery
title: VoIP.ms SMS DID configuration uses setSMS, not setDIDInfo
description: Search confirmed API fields and methods for enabling SMS on a DID
resource: agentmemory://observation/obs_mxemwp1n_f9f5f2a27039
tags: ["voip.ms API", "DID SMS provisioning", "getDIDsInfo", "setSMS", "SMS webhook callback", "SMS dialing mode", "discovery"]
timestamp: 2026-12-08T11:47:10.667656+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

The web search found that VoIP.ms SMS provisioning is handled through setSMS rather than setDIDInfo. Documentation shows getDIDsInfo reports SMS capability and current settings, while setSMS enables or disables SMS and configures related delivery options.

## Facts
- The search queried whether voip.ms setDIDInfo has an sms_enabled parameter to enable SMS on a DID.
- getDIDsInfo retrieves DID details including sms_available, sms_enabled, sms_email, sms_forward, sms_url_callback, and SMPP fields.
- sms_available indicates whether a DID supports SMS; sms_enabled indicates whether SMS is currently enabled.
- setSMS enables or disables SMS on a DID and requires did and enable parameters, with 1 for enable and 0 for disable.
- setSMS also configures SMS delivery settings such as email, forwarding, webhook/callback, and retry behavior.
- Rust voip-ms SetSMSParams includes enabled, sms_dialing_mode, and sms_sip_account_enabled options.
- sms_dialing_mode values include 0 (no mode chosen), 1 (NANPA, 10 digits without +1), and 2 (E.164 with +1).
- The python-voipms library exposes an sms(did, enable, **kwargs) method.

## Concepts
- voip.ms API
- DID SMS provisioning
- getDIDsInfo
- setSMS
- SMS webhook callback
- SMS dialing mode

_Importance: 5 · Confidence: 1_
