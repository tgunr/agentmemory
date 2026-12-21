---
type: CommandRun
title: Listed all project rows across Hermes SQLite databases
description: Terminal command querying projects.db across /Users/davec/.hermes profiles
resource: agentmemory://observation/obs_mtf5a8fw_6e45ac2fed85
tags: ["SQLite database", "project registry", "Hermes profiles", "commandrun"]
timestamp: 2026-08-30T01:42:46.072011+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

A terminal command iterated over all projects.db files in /Users/davec/.hermes and its profile subdirectories, printing project id, name, slug, and primary_path for each. The output revealed a multi-profile project registry spanning local directories and external volumes, useful for understanding the Hermes project inventory and workspace layout.

## Facts
- Main projects.db at /Users/davec/.hermes/projects.db contains 5 projects including WebSite, OpenWarp, designs, TurboQuant, and Leveler
- Profile databases found for ai, cc, develop, personal, shop, and systems under /Users/davec/.hermes/profiles/
- ai profile includes Hermes project at /Users/davec/.hermes and MCP at /Users/davec/.hermes/profiles/ai/workspace/mcp
- systems profile includes workspace projects: mini, pro, pveroot, pvedavec, redline, mikrotik
- /Volumes/davec exists but output was truncated before confirming .hermes presence
- Command searched /Users/davec maxdepth 5 for additional projects.db files (results truncated)

## Concepts
- SQLite database
- project registry
- Hermes profiles

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`
- `/Users/davec/.hermes/profiles/shop/projects.db`
- `/Users/davec/.hermes/profiles/systems/projects.db`

_Importance: 5 · Confidence: 1_
