---
type: CommandRun
title: Failed himalaya envelope list command due to invalid argument
description: Terminal command returned exit code 2 with unrecognized 'after' argument
resource: agentmemory://observation/obs_mxyru4p6_ab2e4188ad71
tags: ["CLI argument validation", "himalaya email client", "command line error handling", "commandrun"]
timestamp: 2026-12-22T14:00:32.586311+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

A terminal command using the himalaya CLI to list Gmail envelopes failed because the 'after 2026-12-20' argument is not supported by the himalaya envelope list subcommand. The user likely intended to filter emails by date but used incorrect CLI syntax, resulting in an immediate error before any network or data operation occurred.

## Facts
- Command executed: himalaya envelope list --account gmail --page-size 20 after 2026-12-20
- Exit code: 2
- Error message: error: unexpected argument 'after' found
- Duration: 89ms
- Account targeted: gmail
- Page size requested: 20

## Concepts
- CLI argument validation
- himalaya email client
- command line error handling

_Importance: 3 · Confidence: 1_
