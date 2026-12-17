---
type: CommandRun
title: Command Failure: himalaya envelope list
description: Attempted to list envelopes with an invalid 'date' argument
resource: agentmemory://observation/obs_mxkhgdgl_7489e7027a8e
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-12-12T14:01:08.133952+00:00
source: agentmemory
session_id: local-ec10e594fafcb1eaa922ad57d9eb3c35ca34b01c639f87328d49f88cfb4201fa
importance: 3
confidence: 1
---
# Summary

The attempt to list himalaya envelopes for a specific date failed because the 'date' argument is not recognized by the command syntax. The user needs to check the 'himalaya' CLI help documentation to find the correct flag for filtering by date.

## Facts
- Command executed: himalaya envelope list --account default --page-size 50 date 2026-12-11
- Exit code: 2
- Error message: unexpected argument 'date' found

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 3 · Confidence: 1_
