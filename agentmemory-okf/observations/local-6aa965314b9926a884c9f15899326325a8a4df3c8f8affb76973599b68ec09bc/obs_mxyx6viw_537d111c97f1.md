---
type: CommandRun
title: Himalaya CLI message read fails with invalid --preview flag
description: Terminal command attempted to read emails using himalaya with unsupported --preview argument
resource: agentmemory://observation/obs_mxyx6viw_537d111c97f1
tags: ["Himalaya CLI email client", "command-line argument validation", "himalaya message read", "commandrun"]
timestamp: 2026-12-22T16:30:25.304261+00:00
source: agentmemory
session_id: local-6aa965314b9926a884c9f15899326325a8a4df3c8f8affb76973599b68ec09bc
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to read three email messages using the himalaya CLI with an unsupported --preview flag. The command failed for all message IDs (114903, 114902, 114906) because himalaya message read does not accept a --preview argument; the correct usage is himalaya message read --account <NAME> <ID>. The shell exit code was 0 even though the CLI returned errors.

## Facts
- Tool: terminal, command ran himalaya message read --account gmail --preview for message IDs 114903, 114902, 114906
- Error: unexpected argument '--preview' found for all three message IDs
- Correct usage: himalaya message read --account <NAME> <ID> (no --preview flag supported)
- Command exit code was 0 despite errors in CLI output
- Himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- Himalaya CLI email client
- command-line argument validation
- himalaya message read

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
