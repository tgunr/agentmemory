---
type: CommandRun
title: VoIP.ms sub account created via API
description: Terminal command executed Python script calling createSubAccount method
resource: agentmemory://observation/obs_mxerv36r_37d7dc4e3c41
tags: ["VoIP.ms API", "REST API authentication", "sub account creation", "heredoc script execution", "commandrun"]
timestamp: 2026-12-08T14:05:53.763781+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script was run through the terminal using a heredoc to authenticate against the VoIP.ms REST API and create a new sub account. The API returned success with account ID 867754 (581289_iphone) configured for an iOS app named Hermes. The command executed without error after being auto-approved despite the heredoc script execution flag.

## Facts
- Tool: terminal, command duration 58662ms, exit code 0, status ok
- API method: createSubAccount on https://voip.ms/api/v1/rest.php
- Created sub account: id 867754, account 581289_iphone, username iphone
- Parameters: description iOS app (Hermes), protocol 1, auth_type 1, device_type 1, allowed_codecs ulaw;g722, nat yes, dtmf_mode RFC2833, international_route 1, lock_international 1, canada_routing 1, music_on_hold default, language en
- Credentials sourced from VOIPMS_API_USERNAME and VOIPMS_API_PASSWORD environment variables
- Command was flagged for script execution via heredoc and auto-approved by saved 'always' approval

## Concepts
- VoIP.ms API
- REST API authentication
- sub account creation
- heredoc script execution

## Files
- `terminal`

_Importance: 5 · Confidence: 1_
