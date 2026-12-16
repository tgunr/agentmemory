---
type: CommandRun
title: Search macOS keychain for VoIP.ms credentials
description: Attempting to retrieve internet and generic passwords via security tool
resource: agentmemory://observation/obs_mxemu8jr_1f71640bb209
tags: ["macOS keychain", "security command line tool", "credential retrieval", "commandrun"]
timestamp: 2026-12-08T11:45:15.975352+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 3
confidence: 1
---
# Summary

The agent executed a shell loop using the macOS 'security' command to locate VoIP.ms account details (account, server, protocol) in the system keychain. No matching credentials were found in the keychain for the specified service names.

## Facts
- Command targeted 'voip.ms', 'www.voip.ms', and 'portal.voip.ms' service strings
- Command attempted to filter for 'acct', 'srvr', and 'ptcl' fields
- The 'security' command returned 'The specified item could not be found in the keychain'

## Concepts
- macOS keychain
- security command line tool
- credential retrieval

_Importance: 3 · Confidence: 1_
