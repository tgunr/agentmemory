---
type: discovery
title: Google Workspace OAuth scopes exclude YouTube; no vault refs in commands.py
description: Inspected setup.py SCOPES and searched for youtube/vault references
resource: agentmemory://observation/obs_mxym44zs_39a1efacc5a0
tags: ["OAuth scopes", "Google Workspace skill", "YouTube API", "discovery"]
timestamp: 2026-12-22T11:20:21.832958+00:00
source: agentmemory
session_id: local-f9d213565e4d34fdedf9f29dcd35d420c407f1283e2746f4025323ec8a15a03a
importance: 4
confidence: 1
---
# Summary

The Google Workspace skill's OAuth setup defines scopes for Gmail, Calendar, Drive, Contacts, Spreadsheets, and Documents, but does not request any YouTube scope. Additionally, no vault-related code exists in hermes_cli/commands.py. This means YouTube access and vault command handling are not currently implemented in these locations.

## Facts
- SCOPES in ~/.hermes/skills/productivity/google-workspace/scripts/setup.py include gmail (readonly/send/modify), calendar, drive, contacts.readonly, spreadsheets, documents
- No YouTube scope present in the SCOPES list
- grep for 'youtube' across ~/.hermes/skills/productivity/google-workspace/ returned no results
- grep for 'vault' in ~/.hermes/hermes-agent/hermes_cli/commands.py returned no results

## Concepts
- OAuth scopes
- Google Workspace skill
- YouTube API

## Files
- `~/.hermes/skills/productivity/google-workspace/scripts/setup.py`
- `~/.hermes/hermes-agent/hermes_cli/commands.py`

_Importance: 4 · Confidence: 1_
