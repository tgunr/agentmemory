---
type: CommandRun
title: VoIP.ms subaccount creation script failed with SSL/network error
description: Python urllib script calling voip.ms API createSubAccount and getSubAccounts
resource: agentmemory://observation/obs_mxerptfn_96bd0e141f4d
tags: ["voip.ms REST API", "Python urllib SSL connection", "createSubAccount", "subaccount provisioning", "commandrun"]
timestamp: 2026-12-08T14:01:47.843618+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script was executed to interact with the voip.ms REST API, attempting to create a subaccount for an iOS app and then retrieve existing subaccounts. The command failed after ~31 seconds with an SSL/network connection error during the urllib urlopen call, exiting with code 1. The traceback indicates the connection broke during the SSL handshake phase, preventing any API response from being received.

## Facts
- Tool: terminal, duration: 30902ms, status: error, exit code 1
- task_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
- tool_call_id: call_991c52a421a9bb39ac3740d6
- Command attempted to create subaccount "iphone" (description: iOS app (Hermes), callerid: 7269991835) then list all subaccounts
- Traceback shows failure in urllib.request.urlopen during SSL handshake at ssl.py:1327 recv_into
- Python 3.14.9+20261021-darwin-arm64 on macOS (/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/)
- API credentials passed via environment variables VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD (values redacted)

## Concepts
- voip.ms REST API
- Python urllib SSL connection
- createSubAccount
- subaccount provisioning

## Files
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/lib/python3.14/urllib/request.py`
- `/Users/davec/.hermes/tools/python-3.14.9+20261021-darwin-arm64/lib/python3.14/ssl.py`

_Importance: 5 · Confidence: 1_
