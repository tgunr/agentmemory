---
type: CommandRun
title: Himalaya Gmail message read failed due to unsupported --preview flag
description: Terminal command attempted to read two Gmail messages via himalaya CLI
resource: agentmemory://observation/obs_mxzhk5pb_55a2453fbeae
tags: ["himalaya CLI", "command line argument error", "Gmail email reading", "commandrun"]
timestamp: 2026-12-23T02:00:37.343564+00:00
source: agentmemory
session_id: local-91b725d1e7de1092d9941cde3dea7db9f3d107319fefa5a0c379ea4d0de537ae
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read Gmail messages 114926 and 114901 using the himalaya CLI with a --preview flag, but himalaya message read does not support that argument. Both reads failed with "unexpected argument '--preview' found", showing the correct usage is himalaya message read --account <NAME> <ID>. The command exited with code 0 despite the per-message errors.

## Facts
- Command: cd /tmp; for id in 114926 114901; do echo "=== gmail $id"; /opt/homebrew/bin/himalaya message read $id --account gmail --preview --no-headers 2&>1 | head -15; done
- Tool: terminal, exit_code: 0, duration_ms: 204
- Error for message 114926: unexpected argument '--preview' found
- Error for message 114901: unexpected argument '--preview' found
- Correct usage per himalaya: himalaya message read --account <NAME> <ID> (no --preview flag)
- Account: gmail; Message IDs attempted: 114926, 114901

## Concepts
- himalaya CLI
- command line argument error
- Gmail email reading

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
