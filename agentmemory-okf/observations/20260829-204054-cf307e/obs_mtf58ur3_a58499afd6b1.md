---
type: CommandRun
title: SQLite query across Hermes project databases
description: Searched projects.db and profiles/*/projects.db for davec/Home matches and /Volumes/davec folders
resource: agentmemory://observation/obs_mtf58ur3_a58499afd6b1
tags: ["SQLite database query", "Hermes project database", "project_folders table", "profiles/*/projects.db", "commandrun"]
timestamp: 2026-08-30T01:41:41.676827+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

A terminal command executed SQLite queries across all Hermes project databases to inventory projects with "davec" or "Home" in name/slug/path and project_folders pointing to /Volumes/davec. Results span 9 database files across profiles (ai, cc, default, develop, ollama, personal, ranch, shop, systems), revealing project metadata, paths, and folder relationships. This matters for understanding project distribution and external volume usage in the Hermes configuration.

## Facts
- Query ran in /Users/davec/.hermes against projects.db and profiles/*/projects.db
- Projects matching davec/Home found in projects.db (OpenWarp, designs, TurboQuant), profiles/ai (Hermes, MCP, TurboQuant), profiles/cc (Eufy Bed Jig), profiles/develop (VoidBreath, Factor, TiltPal), profiles/personal (Recipies, banking), profiles/systems (mini, pro, pveroot, pvedavec, redline, mikrotik)
- TiltPal project at p_2248a3a4 uses primary path /Volumes/davec/Work/tiltpal in profiles/develop/projects.db
- Hermes root project a3db4080-5a4c-48f0-a513-c4a01de448ad has primary path /Users/davec/.hermes in profiles/ai/projects.db
- project_folders table shows additional non-primary paths like Xcode projects, workspace folders, and skill-workspaces

## Concepts
- SQLite database query
- Hermes project database
- project_folders table
- profiles/*/projects.db

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/ollama/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`
- `/Users/davec/.hermes/profiles/ranch/projects.db`
- `/Users/davec/.hermes/profiles/shop/projects.db`
- `/Users/davec/.hermes/profiles/systems/projects.db`

_Importance: 5 · Confidence: 1_
