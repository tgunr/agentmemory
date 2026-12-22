---
type: CommandRun
title: VOIP.ms sub account creation fails: missing NAT parameter
description: Terminal Python script calling voip.ms createSubAccount API
resource: agentmemory://observation/obs_mxerrh4j_cdeaa6a184e0
tags: ["VOIP.ms API", "SIP sub account provisioning", "Python urllib API client", "heredoc script execution", "commandrun"]
timestamp: 2026-12-08T14:03:05.203140+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A Python script invoked the VOIP.ms API to provision a SIP sub account named "iphone" for the Hermes iOS application, but the API rejected the request with a missing_nat error because the NAT parameter was omitted. The terminal command itself exited with code 0 despite the API-level failure. Execution was automatically approved based on a previously saved "always" rule for scripts run via heredoc.

## Facts
- Command used VOIP.ms API method createSubAccount to create account "iphone" for iOS app "Hermes"
- API returned {"status": "missing_nat", "message": "NAT was not provided"}
- Command duration 15226 ms; shell exit code 0
- API credentials passed via VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD environment variables (redacted)
- Execution auto-approved under saved "always" approval for heredoc scripts
- Request parameters included protocol=1, auth_type=1, device_type=1, allowed_codecs=ulaw;g722

## Concepts
- VOIP.ms API
- SIP sub account provisioning
- Python urllib API client
- heredoc script execution

_Importance: 4 · Confidence: 1_
