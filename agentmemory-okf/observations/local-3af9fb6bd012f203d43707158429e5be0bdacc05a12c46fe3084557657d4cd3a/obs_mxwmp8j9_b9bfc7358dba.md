---
type: CommandRun
title: Himalaya message read failed with unsupported --preview flag
description: Terminal command reading Gmail messages 114809-114817
resource: agentmemory://observation/obs_mxwmp8j9_b9bfc7358dba
tags: ["himalaya CLI", "command-line argument validation", "Gmail email reading", "commandrun"]
timestamp: 2026-12-21T02:01:13.845498+00:00
source: agentmemory
session_id: local-3af9fb6bd012f203d43707158429e5be0bdacc05a12c46fe3084557657d4cd3a
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to read six Gmail messages via the himalaya CLI, passing --preview and --no-headers flags. Every invocation failed because --preview is not accepted by himalaya message read; the tool's usage is himalaya message read --account <NAME> <ID>. Although errors appeared in the output, the shell exit code remained 0.

## Facts
- Command looped through message IDs 114809, 114813, 114812, 114815, 114816, 114817 using /opt/homebrew/bin/himalaya message read --account gmail --preview --no-headers
- All six invocations failed with error: unexpected argument '--preview' found
- Correct usage shown in error: himalaya message read --account <NAME> <ID>
- Tool duration was 196ms; exit code was 0 despite stderr errors

## Concepts
- himalaya CLI
- command-line argument validation
- Gmail email reading

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
