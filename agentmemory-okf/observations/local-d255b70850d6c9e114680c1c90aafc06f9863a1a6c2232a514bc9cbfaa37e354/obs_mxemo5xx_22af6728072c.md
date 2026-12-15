---
type: file_write
title: Create voipms_check.py script
description: Script to interact with VoIP.ms REST API
resource: agentmemory://observation/obs_mxemo5xx_22af6728072c
tags: ["REST API", "VoIP.ms API", "Python urllib", "API authentication", "file_write"]
timestamp: 2026-12-08T11:40:32.661656+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A Python script was created to programmatically check account balance and DID information via the VoIP.ms API. This is likely for verifying specific DID configurations or account status.

## Facts
- Uses VoIP.ms API base URL: https://voip.ms/api/v1/rest.php
- Retrieves credentials from environment variables VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD
- Implements getBalance and getDIDsInfo methods
- Filters DIDs to specifically look for numbers ending in 9991835

## Concepts
- REST API
- VoIP.ms API
- Python urllib
- API authentication

## Files
- `/tmp/voipms_check.py`

_Importance: 4 · Confidence: 1_
