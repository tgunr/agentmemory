---
type: Search
title: Search for command catalog origin returns no matches
description: Searched ~/.hermes/hermes-agent/hermes_gateway/web_server.py for catalog/command-related terms
resource: agentmemory://observation/obs_mt2zhotb_a1e9bc5dfa1d
tags: ["command catalog", "skill listing", "slash commands", "search"]
timestamp: 2026-08-21T13:27:22.075519+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 2
confidence: 1
---
# Summary

A terminal grep command was run to identify where /commands or skill listing originates in the Hermes gateway web server. The search for catalog-related and command-list-related terms found no matches, indicating the command catalog implementation may be elsewhere or use different naming.

## Facts
- Grep search for getCatalog, catalog, canon, command_list, get_commands, slash_commands returned no results
- Exit code was 0 with empty output
- Searched file path: ~/.hermes/hermes-agent/hermes_gateway/web_server.py

## Concepts
- command catalog
- skill listing
- slash commands

## Files
- `~/.hermes/hermes-agent/hermes_gateway/web_server.py`

_Importance: 2 · Confidence: 1_
