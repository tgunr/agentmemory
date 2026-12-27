---
type: discovery
title: Inspected Hermes projects.db and gateway process state
description: Python script executed via execute_code tool
resource: agentmemory://observation/obs_mupx7k3c_34ceaaebc401
tags: ["SQLite database inspection", "Hermes gateway", "HERMES_HOME", "process discovery", "discovery"]
timestamp: 2026-10-01T19:21:54.549214+00:00
source: agentmemory
session_id: 20261001_132750_ad16bd
importance: 4
confidence: 1
---
# Summary

A Python script investigated which projects.db the live Hermes gateway uses by checking HERMES_HOME and reading row counts from two candidate database paths. The primary database at /Users/davec/.hermes/projects.db has 10 projects while the profile-default database has 0. No matching live gateway process was found, so the actively used database could not be confirmed from a running process.

## Facts
- HERMES_HOME environment variable is /Users/davec/.hermes
- /Users/davec/.hermes/projects.db contains 10 projects
- /Users/davec/.hermes/profiles/default/projects.db contains 0 projects
- No live gateway process matching "hermes_cli.main serve --host 127.0.0.1 --port 0" was found (pgrep returned empty)
- Script execution succeeded with exit code 0 and 0.03s duration

## Concepts
- SQLite database inspection
- Hermes gateway
- HERMES_HOME
- process discovery

## Files
- `/Users/davec/.hermes/projects.db`
- `/Users/davec/.hermes/profiles/default/projects.db`

_Importance: 4 · Confidence: 1_
