---
type: CommandRun
title: Terminal command failed: session glob lookup
description: Looked for a Hermes session file matching a task ID pattern
resource: agentmemory://observation/obs_mxud3wm2_8c460712bd8e
tags: ["shell debugging", "Hermes sessions", "commandrun"]
timestamp: 2026-12-19T11:57:09.722769+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 2
confidence: 1
---
# Summary

The command failed because no session file matched the requested task ID glob. The directory listing still showed available request dump files and sessions.json, but the targeted file was not present.

## Facts
- Command listed ~/.hermes/sessions/ and searched for local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3* files
- No matching session file was found; F= was empty
- The ls output showed request_dump JSON files and sessions.json in ~/.hermes/sessions/
- Command exited with status 1

## Concepts
- shell debugging
- Hermes sessions

## Files
- `~/.hermes/sessions/`

_Importance: 2 · Confidence: 1_
