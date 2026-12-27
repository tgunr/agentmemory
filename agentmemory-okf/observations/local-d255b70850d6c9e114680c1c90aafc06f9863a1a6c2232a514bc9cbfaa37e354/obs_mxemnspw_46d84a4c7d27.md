---
type: discovery
title: Apple Notes search for "voip" exposed VoIP and Google credentials
description: mcp__apple_mcp__notes search returned stored secrets
resource: agentmemory://observation/obs_mxemnspw_46d84a4c7d27
tags: ["credential exposure", "VoIP", "API token", "secrets management", "Apple Notes", "1Password", "discovery"]
timestamp: 2026-12-08T11:40:15.524810+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 8
confidence: 1
---
# Summary

A search of Apple Notes for "voip" surfaced notes containing VoIP infrastructure credentials, API tokens, and a Google App Password. This indicates secrets are stored in plain text within Notes, representing a credential exposure risk that should be remediated by rotating exposed values and moving them to a proper secrets manager.

## Facts
- Searched Apple Notes via mcp__apple_mcp__notes with query "voip"; operation completed successfully in ~109 seconds
- Results included voip.ms API Password, API Token, PJSIP trunk credentials for dallas1.voip.ms (user fpbx), extensions 100/101, inbound/outbound route details
- Results also included a Google App Password and a reference to Hamvoip and 1Password
- Actual credential values were observed in tool output but are stripped from this record per security policy

## Concepts
- credential exposure
- VoIP
- API token
- secrets management
- Apple Notes
- 1Password

## Files
- `mcp__apple_mcp__notes`

_Importance: 8 · Confidence: 1_
