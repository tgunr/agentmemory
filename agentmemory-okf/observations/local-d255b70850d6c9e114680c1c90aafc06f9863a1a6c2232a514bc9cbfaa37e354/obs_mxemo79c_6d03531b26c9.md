---
type: CommandRun
title: Execution of voipms_check.py failed
description: Python script for VOIPMS API balance check returned 403 Forbidden
resource: agentmemory://observation/obs_mxemo79c_6d03531b26c9
tags: ["HTTP 403 Forbidden", "API Authentication", "urllib.request", "VOIPMS API", "commandrun"]
timestamp: 2026-12-08T11:40:34.368034+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

An attempt to check the VOIPMS API balance using a temporary Python script failed due to an HTTP 403 Forbidden error. This suggests the provided API credentials or the request headers are insufficient to authorize the call to the VOIPMS endpoint.

## Facts
- The command executed was `python3 /tmp/voipms_check.py` with environment variables for VOIPMS credentials.
- The script failed at line 11 in the `call` function during `urllib.request.urlopen`.
- The error is a `urllib.error.HTTPError: HTTP Error 403: Forbidden`.
- The error occurs when trying to execute `call("getBalance")`.

## Concepts
- HTTP 403 Forbidden
- API Authentication
- urllib.request
- VOIPMS API

## Files
- `/tmp/voipms_check.py`

_Importance: 5 · Confidence: 1_
