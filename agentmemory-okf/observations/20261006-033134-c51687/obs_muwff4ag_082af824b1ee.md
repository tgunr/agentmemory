---
type: Search
title: Searched for project config JSON files in .hermes
description: Tool: search_files on /Users/davec/.hermes
resource: agentmemory://observation/obs_muwff4ag_082af824b1ee
tags: ["file search", "hidden and gitignored files", "search"]
timestamp: 2026-10-06T08:38:17.462398+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

The agent ran a file search under /Users/davec/.hermes looking for project-related JSON/database files. No visible matches were found, but 3473 matches exist across 50 hidden/gitignored files, including telemetry metrics, web UI sessions, and an OpenRPC gateway contract, all excluded by default visibility rules.

## Facts
- Searched for *.json matching pattern imgtagplsu|desktop_project|projects.json|projects.sqlite|projects.db
- 0 matches found in visible files
- 3473 matches exist across 50 hidden or gitignored files, excluded by default
- Example hidden files include telemetry outbox JSON, webui session JSONs, and gateway-contract.openrpc.json

## Concepts
- file search
- hidden and gitignored files

## Files
- `/Users/davec/.hermes/telemetry/shared_metrics/outbox/2fd2d67d-18f1-4a0f-8158-9884b4551901.json`
- `/Users/davec/.hermes/webui/sessions/a9f0b22bda1a.json`
- `/Users/davec/.hermes/webui/sessions/bc9da2941347.json`
- `/Users/davec/.hermes/webui/sessions/20260623_161004_1bf805.json`
- `/Users/davec/.hermes/hermes-agent/apps/shared/src/gateway-contract.openrpc.json`

_Importance: 3 · Confidence: 1_
