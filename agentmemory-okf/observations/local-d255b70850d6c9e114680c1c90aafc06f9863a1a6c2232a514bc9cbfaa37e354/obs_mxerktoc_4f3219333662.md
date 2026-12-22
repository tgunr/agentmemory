---
type: CommandRun
title: VoIP.ms API getSubAccounts query via Python script
description: Terminal command executed with env credentials to fetch sub-account details
resource: agentmemory://observation/obs_mxerktoc_4f3219333662
tags: ["VoIP.ms API", "REST API authentication", "sub-account provisioning", "heredoc script execution", "commandrun"]
timestamp: 2026-12-08T13:57:54.876724+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 5
confidence: 1
---
# Summary

A Python script was executed via terminal to query the VoIP.ms API getSubAccounts endpoint using environment variables for credentials. The request succeeded and returned a single sub-account record with detailed SIP configuration including caller ID, codecs, and protocol settings. The command triggered an approval flag for heredoc execution but was auto-approved.

## Facts
- Tool: terminal, command ran Python heredoc script querying VoIP.ms REST API
- API method: getSubAccounts, base URL: https://voip.ms/api/v1/rest.php
- API username from env: davec@polymicro.net, password from env (redacted)
- Status: ok, exit_code: 0, duration: 2295ms
- One sub-account returned: id 859050, account 581289_fpbx, username fpbx
- Account details: callerid_number 7269991835, allowed_codecs ulaw;g722, protocol 1, auth_type 1
- Command was flagged for heredoc script execution and auto-approved by saved 'always' approval

## Concepts
- VoIP.ms API
- REST API authentication
- sub-account provisioning
- heredoc script execution

_Importance: 5 · Confidence: 1_
