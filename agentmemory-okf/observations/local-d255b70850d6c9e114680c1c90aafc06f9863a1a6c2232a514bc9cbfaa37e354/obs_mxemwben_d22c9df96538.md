---
type: Error
title: VoIP.ms API balance check failed with HTTP 403 Forbidden
description: Python script /tmp/voipms_check.py rejected by VoIP.ms API
resource: agentmemory://observation/obs_mxemwben_d22c9df96538
tags: ["VoIP API", "HTTP 403 Forbidden", "API authentication", "urllib", "error"]
timestamp: 2026-12-08T11:46:52.991564+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to query the VoIP.ms account balance using a Python script with API credentials, but the API returned HTTP 403 Forbidden. The script uses urllib.request.urlopen to call the getBalance endpoint and crashed with an unhandled HTTPError. This indicates either invalid API credentials, insufficient permissions, or IP/rate limiting by the VoIP.ms API.

## Facts
- Command executed: VOIPMS_API_USERNAME='davec@polymicro.net' VOIPMS_API_[REDACTED_SECRET] python3 /tmp/voipms_check.py
- Error: urllib.error.HTTPError: HTTP Error 403: Forbidden
- Failure occurred at voipms_check.py line 18 calling getBalance API endpoint
- Exit code: 1, duration: 650ms
- Python version: 3.14.9+20261021 on darwin-arm64

## Concepts
- VoIP API
- HTTP 403 Forbidden
- API authentication
- urllib

## Files
- `/tmp/voipms_check.py`

_Importance: 5 · Confidence: 1_
