---
type: discovery
title: Listed all projects from Hermes database
description: Queried ~/.hermes/projects.db via sqlite3 to enumerate project records
resource: agentmemory://observation/obs_mxxxbov1_e700ef9b9e0b
tags: ["SQLite database query", "Hermes project inventory", "proyectos", "discovery"]
timestamp: 2026-12-21T23:46:23.773685+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

A terminal command queried the Hermes projects SQLite database to list all registered projects. The query succeeded, returning 25 projects with their IDs, slugs, names, descriptions, and primary filesystem paths, giving a full inventory of the user's project workspace structure.

## Facts
- Tool used: terminal running sqlite3 against ~/.hermes/projects.db
- Command: SELECT id, slug, name, description, primary_path FROM projects; piped through head -30
- 25 project records returned with exit code 0 and no error
- Notable projects include: hermes (at /Users/davec/.hermes), hermesagent (at /Users/davec/.hermes/hermes-agent), website, openwarp, dxf, develop, home, laser, software, products, freefall
- Project paths span /Volumes/www, /Users/davec/Work, /Users/davec/.hermes, /Volumes/projects, /Volumes/design, and /Volumes/projects/Equipment
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45

## Concepts
- SQLite database query
- Hermes project inventory
- proyectos

## Files
- `~/.hermes/projects.db`

_Importance: 3 · Confidence: 1_
