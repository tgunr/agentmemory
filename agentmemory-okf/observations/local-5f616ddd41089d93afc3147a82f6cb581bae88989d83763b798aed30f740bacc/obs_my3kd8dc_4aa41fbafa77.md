---
type: CommandRun
title: himalaya email read fails due to invalid --preview flag
description: Terminal command attempting to read Gmail messages via himalaya CLI
resource: agentmemory://observation/obs_my3kd8dc_4aa41fbafa77
tags: ["himalaya CLI", "command-line argument validation", "commandrun"]
timestamp: 2026-12-25T22:30:17.760550+00:00
source: agentmemory
session_id: local-5f616ddd41089d93afc3147a82f6cb581bae88989d83763b798aed30f740bacc
importance: 4
confidence: 1
---
# Summary

The terminal command tried to preview three email messages using himalaya CLI with an invalid --preview flag, causing all reads to fail. This matters because the email retrieval script needs to be corrected to use the proper himalaya syntax without the unsupported --preview argument.

## Facts
- Command attempted to read messages 115053, 115050, and 115063 using himalaya message read --account gmail --preview 50
- All three attempts failed with "error: unexpected argument '--preview' found"
- Correct usage per himalaya help: himalaya message read --account <NAME> <ID>
- Command exit code was 0 despite all reads erroring
- Himalaya binary located at /opt/homebrew/bin/himalaya

## Concepts
- himalaya CLI
- command-line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
