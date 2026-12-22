---
type: CommandRun
title: VoIP.ms sub-accounts queried via API
description: Python script fetched two SIP sub-account configurations
resource: agentmemory://observation/obs_mxervkvp_905d3d2218a8
tags: ["VoIP.ms API", "sub-account enumeration", "SIP credentials", "Python urllib", "heredoc execution", "commandrun"]
timestamp: 2026-12-08T14:06:16.693293+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script queried the VoIP.ms REST API to enumerate sub-accounts, returning two SIP endpoints: a FreePBX trunk and an iOS app registered as Hermes. Both use ulaw/g722 codecs with NAT enabled and RFC2833 DTMF. The command was flagged for heredoc execution but auto-approved under a saved policy.

## Facts
- Queried VoIP.ms API getSubAccounts method using python3 with urllib
- Found account 581289_fpbx (username: fpbx, device_type: 1, codecs: ulaw;g722, nat: yes, dtmf_mode: rfc2833)
- Found account 581289_iphone (username: iphone, description: iOS app (Hermes), device_type: 1, codecs: ulaw;g722, nat: yes, dtmf_mode: RFC2833)
- API username davec@polymicro.net passed via environment variable; password redacted
- Command executed via heredoc, flagged for script execution, auto-approved by saved 'always' policy
- Exit code 0, status ok, duration 7716ms

## Concepts
- VoIP.ms API
- sub-account enumeration
- SIP credentials
- Python urllib
- heredoc execution

_Importance: 5 · Confidence: 1_
