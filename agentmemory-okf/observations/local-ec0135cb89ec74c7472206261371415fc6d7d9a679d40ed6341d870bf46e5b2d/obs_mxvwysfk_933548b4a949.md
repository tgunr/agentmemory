---
type: Error
title: Terminal command rejected for backgrounding with &
description: himalaya message read across three accounts failed to run
resource: agentmemory://observation/obs_mxvwysfk_933548b4a949
tags: ["himalaya CLI", "terminal backgrounding restriction", "email monitoring", "error"]
timestamp: 2026-12-20T14:00:49.516904+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

A terminal attempt to read and filter recent himalaya messages across multiple accounts was rejected by the tooling because it used shell backgrounding (&). No email content was retrieved; the command must be reissued without & or via background=true.

## Facts
- Command attempted to read emails from accounts gmail (114797), default (369786), default (369781) using himalaya message read
- Filtered output with grep for error|fail|critical|warning|success|replicat|subject|no space, truncated to 220 chars
- Rejected because command used & backgrounding in foreground terminal call
- Exit code -1; no output produced
- Suggested fix: use background=true with notify_on_complete=true, then run health checks/tests in follow-up calls

## Concepts
- himalaya CLI
- terminal backgrounding restriction
- email monitoring

_Importance: 3 · Confidence: 1_
