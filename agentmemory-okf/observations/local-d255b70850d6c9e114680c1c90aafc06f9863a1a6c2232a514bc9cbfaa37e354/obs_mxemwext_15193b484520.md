---
type: file_edit
title: Add User-Agent header to VoIP.ms API check script
description: Patch replaces bare urlopen call with Request carrying Mozilla/5.0 User-Agent
resource: agentmemory://observation/obs_mxemwext_15193b484520
tags: ["Python urllib request headers", "User-Agent spoofing", "VoIP.ms API", "urlencode query string", "HTTP request patching", "file_edit"]
timestamp: 2026-12-08T11:46:57.569622+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

A small patch to the temporary VoIP.ms API verification script adds a browser-like User-Agent header to the HTTP request, likely to avoid being blocked or rejected by the API endpoint. The change wraps the URL in a urllib.request.Request object while preserving the 30-second timeout and JSON parsing logic; lint passed cleanly.

## Facts
- Patched /tmp/voipms_check.py (resolved to /private/tmp/voipms_check.py) using the patch tool
- Replaced `urllib.request.urlopen(url, timeout=30)` with a `urllib.request.Request(url, headers={"User-Agent": "Mozilla/5.0"})` passed to urlopen with the same 30s timeout
- Script builds a VoIP.ms API query with api_username, api_password, method, content_type=json, and extra params, then urlencode/JSON-parses the response
- Patch succeeded; lint status ok; duration 2165 ms

## Concepts
- Python urllib request headers
- User-Agent spoofing
- VoIP.ms API
- urlencode query string
- HTTP request patching

## Files
- `/tmp/voipms_check.py`

_Importance: 4 · Confidence: 1_
