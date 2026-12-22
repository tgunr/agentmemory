---
type: CommandRun
title: voip.ms createSubAccount API call failed: missing DTMF mode
description: Python script via terminal heredoc calling voip.ms REST API
resource: agentmemory://observation/obs_mxers7p3_c248790eb63b
tags: ["voip.ms API", "createSubAccount", "DTMF mode", "API parameter validation", "commandrun"]
timestamp: 2026-12-08T14:03:39.639446+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script was executed via terminal heredoc to create a VoIP.ms sub account for an iOS app called Hermes. The API rejected the request because the required dtmfmode parameter was not included in the createSubAccount call. The command ran successfully at the shell level but the API returned an error indicating a missing configuration parameter.

## Facts
- Command used voip.ms API method "createSubAccount" with username "iphone", description "iOS app (Hermes)", protocol 1, auth_type 1, device_type 1, allowed_codecs "ulaw;g722", nat "yes"
- API response: status "missing_dtmfmode", message "DTMF Mode was not provided"
- Authentication via VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD environment variables (values redacted)
- Command duration 25692ms, exit code 0, command was flagged for heredoc execution and auto-approved
- Tool call ID: call_e571dc1b431213eb4f5804c7

## Concepts
- voip.ms API
- createSubAccount
- DTMF mode
- API parameter validation

_Importance: 5 · Confidence: 1_
