---
type: CommandRun
title: Query Hermes SQLite project databases across profiles
description: Python script inspecting project/folder counts in Hermes SQLite DBs
resource: agentmemory://observation/obs_mupx02ib_f2ea28e67a73
tags: ["SQLite database querying", "Hermes project database", "profile-based database organization", "HERMES_HOME environment variable", "commandrun"]
timestamp: 2026-10-01T19:16:05.167737+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 5
confidence: 1
---
# Summary

A Python script was executed to inspect SQLite databases under /Users/davec/.hermes, counting projects and project_folders in the main projects.db and each profile's projects.db. The main DB contains 10 projects across 13 folders, while profile databases vary widely, with the cc profile holding the most at 20 projects and several profiles empty. This reveals the distribution of Hermes project data across multiple profile-specific databases.

## Facts
- /Users/davec/.hermes/projects.db: 10 projects, 13 folders
- /Users/davec/.hermes/profiles/default/projects.db: 0 projects, 0 folders
- HERMES_HOME env var: /Users/davec/.hermes
- Profile DBs found: ai (7), cc (20), default (0), designer (0), develop (6), ollama (0), personal (2), ranch (0), shop (2), systems (6) projects

## Concepts
- SQLite database querying
- Hermes project database
- profile-based database organization
- HERMES_HOME environment variable

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/default/projects.db`
- `/Users/davec/.hermes/profiles/ai/projects.db`
- `/Users/davec/.hermes/profiles/cc/projects.db`
- `/Users/davec/.hermes/profiles/designer/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`
- `/Users/davec/.hermes/profiles/ollama/projects.db`
- `/Users/davec/.hermes/profiles/personal/projects.db`
- `/Users/davec/.hermes/profiles/ranch/projects.db`
- `/Users/davec/.hermes/profiles/shop/projects.db`
- `/Users/davec/.hermes/profiles/systems/projects.db`

_Importance: 5 · Confidence: 1_
