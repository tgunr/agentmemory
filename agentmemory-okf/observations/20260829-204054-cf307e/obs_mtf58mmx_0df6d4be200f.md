---
type: CommandRun
title: Queried Hermes profile project databases
description: Listed projects from all profiles via sqlite3 on *.projects.db
resource: agentmemory://observation/obs_mtf58mmx_0df6d4be200f
tags: ["SQLite", "Hermes profiles", "projects.db", "project catalog", "commandrun"]
timestamp: 2026-08-30T01:41:31.156863+00:00
source: agentmemory
session_id: 20260829_204054_cf307e
importance: 5
confidence: 1
---
# Summary

A shell loop queried each profile's projects.db SQLite table to inventory all registered projects, revealing the Hermes project catalog structure across personal, development, AI, and system workspaces.

## Facts
- Command ran in /Users/davec/.hermes against 9 profile databases: default, personal, develop, ranch, shop, ai, cc, ollama, systems
- profiles/ai/projects.db contains Hermes (id a3db4080...) at /Users/davec/.hermes, MCP at /Users/davec/.hermes/profiles/ai/workspace/mcp, agentmemory, EXO, Ollama, Comfy, TurboQuant
- profiles/develop/projects.db contains VoidBreath, Factor, TiltPal, V, CameraGrid, Leveler
- profiles/cc/projects.db contains UV, CNC, Eufy, Amsler Grid, Carlton Crafted, Aspire, Lettering, USPIS, Notes, TSO, Rotary, Epoxy, and others
- profiles/systems/projects.db contains mini, pro, pveroot, pvedavec, redline, mikrotik workspaces under /Users/davec/.hermes/profiles/systems/workspace
- profiles/default, ranch, and ollama returned no project rows
- Some projects have empty primary_path (Aspire, Lettering in cc profile)

## Concepts
- SQLite
- Hermes profiles
- projects.db
- project catalog

## Files
- `/Users/davec/.hermes`
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/systems/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`

_Importance: 5 · Confidence: 1_
