---
type: CommandRun
title: VoIP.ms API Authentication Test
description: Attempting to retrieve account balance via REST API
resource: agentmemory://observation/obs_mxemobmk_7dc95d208ad0
tags: ["REST API", "VoIP.ms API", "authentication failure", "getBalance", "commandrun"]
timestamp: 2026-12-08T11:40:40.028651+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 4
confidence: 1
---
# Summary

The user attempted to verify VoIP.ms API credentials by calling the getBalance method. Both attempts resulted in "invalid_credentials" errors, indicating the provided API username or secret is incorrect.

## Facts
- API endpoint: https://voip.ms/api/v1/rest.php
- Method: getBalance
- The API returned HTTP 200 but with an application-level error
- Error message: "invalid_credentials" (Username or Password is incorrect)
- Tested two variations: standard secret and secret with an appended '='

## Concepts
- REST API
- VoIP.ms API
- authentication failure
- getBalance

## Files
- `/tmp/vm_out.txt`
- `/tmp/vm_out2.txt`

_Importance: 4 · Confidence: 1_
