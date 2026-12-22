---
type: CommandRun
title: VoIP.ms createSubAccount call failed: missing_allowedcodecs
description: Python heredoc script invoked the VoIP.ms REST API to create an iOS SIP subaccount
resource: agentmemory://observation/obs_mxerqzea_c1ccd707bf2d
tags: ["VoIP.ms API", "createSubAccount", "SIP subaccount", "allowed_codecs parameter", "Python urllib API calls", "commandrun"]
timestamp: 2026-12-08T14:02:42.226055+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

The agent attempted to provision a VoIP.ms SIP subaccount for an iOS app using a Python heredoc script. The API rejected the request because no allowed codecs were supplied, so the subaccount was not created; a retry must include an allowed_codecs parameter.

## Facts
- Called VoIP.ms REST endpoint https://voip.ms/api/v1/rest.php with method createSubAccount using a Python urllib script with content_type=json and User-Agent Mozilla/5.0
- Authenticated as username davec@polymicro.net with credentials passed via environment variables VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD (password redacted)
- Subaccount parameters: username=iphone, password=redacted, description="iOS app (Hermes)", protocol=1, auth_type=1, device_type=1
- API response was status "missing_allowedcodecs" with message "Allowed Codecs were not provided", meaning the allowed_codecs parameter is required for createSubAccount
- Command exited with code 0 (no shell error); script took about 12.7 seconds and was auto-approved via a saved 'always' approval for heredoc script execution

## Concepts
- VoIP.ms API
- createSubAccount
- SIP subaccount
- allowed_codecs parameter
- Python urllib API calls

_Importance: 4 · Confidence: 1_
