---
type: file_edit
title: Updated classify SKILL.md script invocation and toggle notes
description: Changed python3 to /usr/bin/python3 and documented --enable behavior
resource: agentmemory://observation/obs_muqmk3a7_7cd96cd9611c
tags: ["MCP server classification", "config.yaml toggle", "dry-run workflow", "file_edit"]
timestamp: 2026-10-02T07:11:29.692556+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

Updated the classify skill documentation to use the absolute python3 path and clarified the script's toggle semantics: --enable is the sole flag, it enables named servers and disables all others, with no --disable option. Also reinforced that dry-run must precede --apply since apply rewrites the live config.yaml.

## Facts
- File edited: /Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md
- Changed script invocation from `python3` to `/usr/bin/python3` for both dry-run and apply commands
- Documented that `--enable` is the only toggle flag: named servers become enabled: true, all others become false
- Noted there is no `--disable` flag
- Added warning that `--apply` rewrites the LIVE config.yaml and dry-run must come first
- Existing note: do not run `hermes mcp reload` (no-op on this install); user toggles MCP off/on in settings via `/reload-mcp now`

## Concepts
- MCP server classification
- config.yaml toggle
- dry-run workflow

## Files
- `/Volumes/alpha/sources/hermes-knowledge/skills/autonomous-ai-agents/classify/SKILL.md`

_Importance: 4 · Confidence: 1_
