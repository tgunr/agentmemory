---
type: CommandRun
title: VoIP subaccount creation failed due to missing international route
description: Terminal Python heredoc calling voip.ms createSubAccount API
resource: agentmemory://observation/obs_mxert7sf_562a6c2975c8
tags: ["voip.ms API", "SIP subaccount provisioning", "international route configuration", "API authentication via environment variables", "commandrun"]
timestamp: 2026-12-08T14:04:26.415943+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script executed via terminal heredoc attempted to create a VoIP subaccount named "iphone" for the iOS app Hermes using the voip.ms REST API. The API rejected the request because no international route was provided, returning a missing_internationalroute error. The shell command completed successfully (exit code 0), but the underlying API operation failed, and execution was auto-approved via a pre-existing 'always' rule for heredoc scripts.

## Facts
- Tool: terminal, duration: 35267ms, exit code: 0, status: ok
- API endpoint: https://voip.ms/api/v1/rest.php, method: createSubAccount
- Subaccount params: username=iphone, description="iOS app (Hermes)", protocol=1, auth_type=1, device_type=1, allowed_codecs="ulaw;g722", nat=yes, dtmf_mode=RFC2833
- API response: status="missing_internationalroute", message="International Route was not provided"
- API credentials passed via environment variables VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD (values redacted)
- Command flagged for heredoc script execution and auto-approved under saved 'always' approval rule

## Concepts
- voip.ms API
- SIP subaccount provisioning
- international route configuration
- API authentication via environment variables

_Importance: 5 · Confidence: 1_
