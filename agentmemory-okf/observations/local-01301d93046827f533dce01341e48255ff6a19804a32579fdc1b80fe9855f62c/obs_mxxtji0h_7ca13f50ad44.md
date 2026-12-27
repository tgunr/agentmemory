---
type: CommandRun
title: himalaya message read rejected invalid --preview flag
description: Terminal command attempted to read Gmail messages 114842, 114841, 114846
resource: agentmemory://observation/obs_mxxtji0h_7ca13f50ad44
tags: ["himalaya CLI", "command-line argument validation", "commandrun"]
timestamp: 2026-12-21T22:00:29.681636+00:00
source: agentmemory
session_id: local-01301d93046827f533dce01341e48255ff6a19804a32579fdc1b80fe9855f62c
importance: 3
confidence: 1
---
# Summary

A terminal command tried to preview three Gmail messages using the himalaya CLI, but the --preview flag is not supported by himalaya message read. Each invocation produced a usage error, though the overall shell exit code remained 0 because head and echo succeeded. The command needs to be corrected by removing --preview.

## Facts
- Command used /opt/homebrew/bin/himalaya message read with --account gmail and --preview for message IDs 114842, 114841, 114846
- himalaya message read does not accept --preview; correct usage is himalaya message read --account <NAME> <ID>
- All three invocations failed with "error: unexpected argument '--preview' found"
- Shell pipeline exit code was 0 despite himalaya errors; command duration 306 ms
- Tool call status ok, is_error false

## Concepts
- himalaya CLI
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
