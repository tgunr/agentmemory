---
type: CommandRun
title: VOIP.ms createSubAccount failed: missing lock_international parameter
description: Terminal heredoc Python script calling VOIP.ms REST API
resource: agentmemory://observation/obs_mxertmnj_c2e5b829d056
tags: ["VOIP.ms API", "SIP sub-account provisioning", "REST API parameter validation", "heredoc script execution", "commandrun"]
timestamp: 2026-12-08T14:04:45.679272+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python heredoc script was executed in the terminal to create a VOIP.ms sub-account for an iOS app named "Hermes". The API rejected the request because the lock_international parameter was not provided, returning a missing_lockinternational error. The command was auto-approved under a standing 'always' rule for heredoc script execution, and secrets were redacted from the tool output.

## Facts
- Tool: terminal, duration: 12223ms, exit code: 0, no script error
- API call: createSubAccount with username "iphone", description "iOS app (Hermes)"
- Parameters sent: protocol=1, auth_type=1, device_type=1, allowed_codecs="ulaw;g722", nat="yes", dtmf_mode="RFC2833", international_route=1
- API response error: {"status": "missing_lockinternational", "message": "Lock International was not provided"}
- Missing required parameter: lock_international
- Command auto-approved via saved 'always' approval for heredoc script execution
- API credentials passed via environment variables and redacted in tool output

## Concepts
- VOIP.ms API
- SIP sub-account provisioning
- REST API parameter validation
- heredoc script execution

_Importance: 5 · Confidence: 1_
