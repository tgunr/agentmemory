---
type: CommandRun
title: VoIP.ms getSubAccounts returned one PBX subaccount
description: Terminal Python heredoc queried the VoIP.ms REST API for subaccounts
resource: agentmemory://observation/obs_mxerqh1o_73d72d2919fe
tags: ["VoIP.ms REST API", "Python urllib", "heredoc script execution", "subaccount lookup", "API authentication via environment variables", "commandrun"]
timestamp: 2026-12-08T14:02:18.444593+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 3
confidence: 1
---
# Summary

A terminal Python heredoc used environment credentials to call the VoIP.ms REST API getSubAccounts method and printed subaccount fields. The response contained a single account, 581289_fpbx, with username fpbx and caller ID 7269991835. The command exited successfully; script execution via heredoc was flagged and auto-approved by a prior always approval.

## Facts
- Command was a Python 3 heredoc run through terminal using urllib.request, urllib.parse, and json.
- It called https://voip.ms/api/v1/rest.php with method=getSubAccounts and content_type=json, authenticating via environment variables VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD.
- The script set a 60-second request timeout and a Mozilla/5.0 User-Agent, then iterated the response accounts and printed account, username, description, protocol, device_type, and callerid_number.
- Output contained one record: account=581289_fpbx, username=fpbx, description empty, protocol=1, device_type=1, callerid_number=7269991835.
- Command exited with code 0 and no error; heredoc script execution was flagged and auto-approved by a saved always approval.

## Concepts
- VoIP.ms REST API
- Python urllib
- heredoc script execution
- subaccount lookup
- API authentication via environment variables

_Importance: 3 · Confidence: 1_
