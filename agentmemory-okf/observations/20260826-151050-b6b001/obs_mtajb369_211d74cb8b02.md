---
type: CommandRun
title: Listed Hermes webui projects from projects.json
description: Ran terminal command to parse /Users/davec/.hermes/webui/projects.json
resource: agentmemory://observation/obs_mtajb369_211d74cb8b02
tags: ["Hermes webui", "project inventory", "JSON parsing", "commandrun"]
timestamp: 2026-08-26T20:16:29.644330+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 3
confidence: 1
---
# Summary

A terminal command parsed the Hermes webui projects.json file to enumerate registered projects. The "agentmemory" project appeared in the inventory alongside 12 other entries, but every path value was missing ("?"), indicating the JSON records names without resolved filesystem paths.

## Facts
- Command read /Users/davec/.hermes/webui/projects.json and printed project names and paths
- Project "agentmemory" found with path value "?"
- Full project list: Hired Work, USPIS, 3D, UV, agentmemory, EXO, Ollama, Comfy, Cron Jobs, Epoxy, ai-local, Cron Jobs
- All project paths displayed as "?" (missing/unpopulated)
- Exit code 0, no errors

## Concepts
- Hermes webui
- project inventory
- JSON parsing

## Files
- `/Users/davec/.hermes/webui/projects.json`

_Importance: 3 · Confidence: 1_
