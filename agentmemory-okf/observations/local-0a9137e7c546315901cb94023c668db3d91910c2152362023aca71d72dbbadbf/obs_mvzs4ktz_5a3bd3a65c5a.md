---
type: CommandRun
title: VoIP.ms API diagnostic probe
description: Querying account status and server information via REST API
resource: agentmemory://observation/obs_mvzs4ktz_5a3bd3a65c5a
tags: ["VoIP.ms REST API", "VoIP registration", "API authentication", "SIP servers", "commandrun"]
timestamp: 2026-11-02T21:37:01.549653+00:00
source: agentmemory
session_id: local-0a9137e7c546315901cb94023c668db3d91910c2152362023aca71d72dbbadbf
importance: 4
confidence: 1
---
# Summary

The agent executed a loop of curl commands against the VoIP.ms REST API to check account configuration. The results indicate that while servers are accessible, there are currently no DIDs or sub-accounts configured, and the registration status is unsuccessful.

## Facts
- getDIDsInfo returned 'no_did'
- getSubAccounts returned 'no_account'
- getRegistrationStatus shows 'registered': 'no'
- getServersInfo retrieved multiple PoP server details (Atlanta, Chicago, Dallas)

## Concepts
- VoIP.ms REST API
- VoIP registration
- API authentication
- SIP servers

_Importance: 4 · Confidence: 1_
