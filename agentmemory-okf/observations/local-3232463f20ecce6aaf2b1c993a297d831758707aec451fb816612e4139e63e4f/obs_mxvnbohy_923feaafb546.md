---
type: CommandRun
title: himalaya message read fails with unsupported --preview flag
description: Shell loop attempted to read 4 email message IDs across gmail and default accounts
resource: agentmemory://observation/obs_mxvnbohy_923feaafb546
tags: ["himalaya CLI", "email client command line", "command argument error", "commandrun"]
timestamp: 2026-12-20T09:30:54.747591+00:00
source: agentmemory
session_id: local-3232463f20ecce6aaf2b1c993a297d831758707aec451fb816612e4139e63e4f
importance: 4
confidence: 1
---
# Summary

A shell loop attempted to read email messages using himalaya CLI with an unsupported --preview flag. All four invocations failed with the same argument error, revealing the correct syntax is himalaya message read --account <NAME> <ID> without --preview.

## Facts
- Command loop tried himalaya message read for IDs 114751 (gmail), 369760, 369767, 369766 (default)
- All attempts failed: error: unexpected argument '--preview' found
- Correct usage per error output: himalaya message read --account <NAME> <ID>
- Account selection: id < 200000 uses gmail, otherwise default
- Binary path: /opt/homebrew/bin/himalaya

## Concepts
- himalaya CLI
- email client command line
- command argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
