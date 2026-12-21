---
type: CommandRun
title: Query project databases across Hermes profiles
description: Python script listing projects from profile and global SQLite databases
resource: agentmemory://observation/obs_muqlgk8d_41b287d5205f
tags: ["SQLite database query", "Hermes profiles", "project inventory", "commandrun"]
timestamp: 2026-10-02T06:40:45.418742+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 3
confidence: 1
---
# Summary

A Python script queried SQLite project databases across multiple Hermes user profiles and a global legacy database. It successfully retrieved project listings (slug, name, primary_path) from five profiles plus the global database, revealing project organization across AI, CNC, systems, and personal categories. The global database contains legacy project entries not present in individual profiles.

## Facts
- Profiled databases checked: default, cc, ai, designer, systems, ollama, personal, ranch, shop
- Databases exist for: cc (20 projects), ai (7 projects), systems (6 projects), personal (2 projects), shop (2 projects)
- Global legacy database at /Users/davec/.hermes/projects.db contains 11 projects
- cc profile projects include Amsler Grid, CNC, CameraGrid, Carlton Crafted, Epoxy, Eufy, INIA, UV, and others
- ai profile projects include Comfy, EXO, Hermes, MCP, Ollama, TurboQuant, agentmemory
- systems profile contains 6 workspace projects: mikrotik, mini, pro, pvedavec, pveroot, redline
- Query executed via Python sqlite3, selecting slug, name, primary_path from projects table
- Script exits successfully with exit code 0, 3175 bytes of output captured

## Concepts
- SQLite database query
- Hermes profiles
- project inventory

## Files
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Users/davec/.hermes/profiles/systems/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`
- `/Users/davec/.hermes/profiles/shop/projects.db`
- `/Users/davec/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
