---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list Gmail envelopes for a specific date
resource: agentmemory://observation/obs_mxok9llv_066850c37ddc
tags: ["CLI argument parsing", "himalaya CLI", "Gmail envelope management", "commandrun"]
timestamp: 2026-12-15T10:30:55.651133+00:00
source: agentmemory
session_id: local-52f7dfa651a8caf1ca3fd93ac421e24c17c9dc326f53d11e3b61abf9ddf645c6
importance: 3
confidence: 1
---
# Summary

The agent attempted to use the himalaya CLI to list Gmail envelopes filtered by a date, but the syntax for the date argument was incorrect according to the tool's parser. This indicates a need to check the correct flag or argument structure for date filtering in himalaya.

## Facts
- Command used: himalaya envelope list --account gmail --page-size 30 'date 2026-12-15'
- The command failed with an "unexpected argument" error
- The error suggests 'date 2026-12-15' is not a valid argument for the list command

## Concepts
- CLI argument parsing
- himalaya CLI
- Gmail envelope management

_Importance: 3 · Confidence: 1_
