---
type: CommandRun
title: Inspected Hermes environment variables and project databases
description: Post-tool-call observation from terminal command
resource: agentmemory://observation/obs_mxyhclrs_51315cd9028b
tags: ["environment variables", "SQLite database", "Hermes configuration", "プロジェクトデータベース", "commandrun"]
timestamp: 2026-12-22T09:06:58.744670+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 4
confidence: 1
---
# Summary

A terminal command was executed to inspect Hermes-related environment variables and query two SQLite project databases. The command succeeded, revealing both ~/.hermes/projects.db (25 projects) and ~/.hermes/profiles/develop/projects.db (1 project) exist with identical file sizes, along with various Hermes configuration environment variables set for the session.

## Facts
- Command checked Hermes env vars and two SQLite project databases
- Environment variables include HERMES_MEDIA_TRUST_RECENT_FILES=1, HERMES_EXEC_ASK=1, HERMES_AGENT=true, HERMES_LOCAL_PASSWORD=***
- ~/.hermes/projects.db exists, 45056 bytes, contains 25 projects
- ~/.hermes/profiles/develop/projects.db exists, 45056 bytes, contains 1 project
- Working directory: /Users/davec/.hermes/hermes-agent/apps/desktop/src
- Exit code 0, duration 100ms, no error

## Concepts
- environment variables
- SQLite database
- Hermes configuration
- プロジェクトデータベース

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/develop/projects.db`

_Importance: 4 · Confidence: 1_
