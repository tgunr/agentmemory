---
type: CommandRun
title: Search Hermes LevelDB for project filter config keys (no matches)
description: Searched Hermes Local Storage LevelDB files for project filter/scope settings
resource: agentmemory://observation/obs_muwfzxxh_842fe00734ea
tags: ["LevelDB", "Hermes local storage", "project filter configuration", "key-value search", "commandrun"]
timestamp: 2026-10-06T08:54:28.992987+00:00
source: agentmemory
session_id: 20261006_033134_c51687
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command via Python to grep Hermes' LevelDB local storage for project filter and project scope configuration keys. No matches were found in either *.log or *.ldb files, suggesting these settings are stored elsewhere or under different key names.

## Facts
- Searched LevelDB *.log and *.ldb files in /Users/davec/Library/Application Support/Hermes/Local Storage/leveldb/
- Search terms: projectFilter, project-filter, sidebarProject, projectScope
- No matching strings found; output contained only the --- separator
- Command completed with exit code 0, no errors

## Concepts
- LevelDB
- Hermes local storage
- project filter configuration
- key-value search

## Files
- `/Users/davec/Library/Application Support/Hermes/Local Storage/leveldb/`

_Importance: 3 · Confidence: 1_
