---
type: CommandRun
title: himalaya envelope list rejected 'date' argument
description: Terminal command run under post_tool_call hook
resource: agentmemory://observation/obs_my3nkt2r_55a28fda4f86
tags: ["himalaya CLI", "command-line argument error", "email envelope listing", "commandrun"]
timestamp: 2026-12-26T00:00:10.035950+00:00
source: agentmemory
session_id: local-1205adfeee43aea29da87324d7613b3213aef278cbbb659dd1dac6fcb0a4469a
importance: 3
confidence: 1
---
# Summary

A terminal command was run to list Gmail email envelopes for 2026-12-24 and 2026-12-25 using the himalaya CLI. The command failed because 'date' is not a valid positional argument for `himalaya envelope list`, producing usage errors for both queries. The correct date-filtering syntax for himalaya still needs to be identified.

## Facts
- Command attempted: himalaya envelope list --account gmail date 2026-12-24 and date 2026-12-25
- Error returned: unexpected argument 'date' found for both dates
- himalaya envelope list only accepts OPTIONS, no positional date argument
- Shell exit code was 0 despite the himalaya error

## Concepts
- himalaya CLI
- command-line argument error
- email envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
