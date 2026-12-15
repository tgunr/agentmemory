---
type: CommandRun
title: Himalaya CLI command failed
description: Attempting to list envelopes for a specific date
resource: agentmemory://observation/obs_mxok9lid_c05211c7ebcf
tags: ["CLI syntax error", "himalaya cli", "command line arguments", "commandrun"]
timestamp: 2026-12-15T10:30:55.525981+00:00
source: agentmemory
session_id: local-52f7dfa651a8caf1ca3fd93ac421e24c17c9dc326f53d11e3b61abf9ddf645c6
importance: 3
confidence: 1
---
# Summary

The user attempted to list envelopes using a date argument that the Himalaya CLI does not recognize in that format. This resulted in a syntax error from the tool, requiring a correction of the CLI arguments.

## Facts
- Command used: himalaya envelope list --account default --page-size 30 'date 2026-12-15'
- The CLI rejected 'date 2026-12-15' as an unexpected argument
- Command exit code was 0 despite the tool returning an error message

## Concepts
- CLI syntax error
- himalaya cli
- command line arguments

_Importance: 3 · Confidence: 1_
