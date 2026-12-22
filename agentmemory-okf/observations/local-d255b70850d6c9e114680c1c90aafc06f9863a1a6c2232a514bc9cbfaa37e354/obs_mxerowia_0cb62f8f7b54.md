---
type: CommandRun
title: VOIP.MS subaccount creation failed, existing account listed
description: Python script called VOIP.MS REST API via terminal heredoc
resource: agentmemory://observation/obs_mxerowia_0cb62f8f7b54
tags: ["VOIP.MS API", "SIP subaccount provisioning", "REST API authentication", "heredoc script execution", "commandrun"]
timestamp: 2026-12-08T14:01:05.170372+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script was executed through the terminal to provision a VOIP.MS sub account for an iOS app. The createSubAccount call failed because the protocol parameter was omitted, but the subsequent getSubAccounts call succeeded and listed an existing fpbx account sharing caller ID 7269991835. Secrets were redacted from the command input.

## Facts
- VOIPMS_API_USERNAME=davec@polymicro.net; VOIPMS_API_PASSWORD was redacted
- createSubAccount for username "iphone" failed: status "missing_protocol", message "Protocol was not provided"
- getSubAccounts returned one account: 581289_fpbx / fpbx / protocol 1 / callerid_number 7269991835 / allowed_codecs ulaw;g722 / nat yes
- Command ran for 16783ms with exit code 0; auto-approved via saved 'always' approval after heredoc flag

## Concepts
- VOIP.MS API
- SIP subaccount provisioning
- REST API authentication
- heredoc script execution

_Importance: 5 · Confidence: 1_
