---
type: CommandRun
title: Queried agent memory sessions and extracted 28 distinct projects
description: Terminal command using Bearer token to localhost agentmemory API
resource: agentmemory://observation/obs_mtajai2i_723c7d51f1e3
tags: ["HTTP API", "Bearer token authentication", "JSON parsing", "Security scanning: pipe to interpreter", "commandrun"]
timestamp: 2026-08-26T20:16:02.296175+00:00
source: agentmemory
session_id: 20260826_151050_b6b001
importance: 4
confidence: 1
---
# Summary

A terminal command inspected local agent memory sessions via an HTTP API using Bearer token authentication. The response was parsed with python3 to list 28 distinct project values spanning local directories, mounted volumes, and the 'hermes' project. The operation triggered a HIGH security alert for piping curl to an interpreter but was auto-approved.

## Facts
- Executed curl with Bearer authorization against http://localhost:3111/agentmemory/sessions
- Piped JSON response to python3 to extract distinct 'project' values from sessions
- Found 28 distinct project values including filesystem paths and 'hermes'
- Security scan flagged command as HIGH risk for piping curl output directly to python3 interpreter
- Command was auto-approved by smart approval despite security flag

## Concepts
- HTTP API
- Bearer token authentication
- JSON parsing
- Security scanning: pipe to interpreter

_Importance: 4 · Confidence: 1_
