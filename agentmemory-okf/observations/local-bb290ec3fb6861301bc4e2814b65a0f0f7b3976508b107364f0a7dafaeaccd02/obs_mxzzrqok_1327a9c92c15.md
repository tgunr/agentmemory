---
type: CommandRun
title: himalaya message read fails with unsupported --preview flag
description: Terminal command attempted to read 5 email messages via himalaya CLI
resource: agentmemory://observation/obs_mxzzrqok_1327a9c92c15
tags: ["himalaya CLI", "email message reading", "command line argument error", "commandrun"]
timestamp: 2026-12-23T10:30:24.212949+00:00
source: agentmemory
session_id: local-bb290ec3fb6861301bc4e2814b65a0f0f7b3976508b107364f0a7dafaeaccd02
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read five email messages using the himalaya CLI with an unsupported --preview flag. Every invocation returned the same argument error, indicating himalaya message read does not accept --preview and requires the syntax himalaya message read --account <NAME> <ID>. The command must be corrected before it can successfully retrieve message content.

## Facts
- Command loop ran himalaya message read --account default --preview --no-headers for message IDs 370020, 370019, 370013, 370023, 370022
- All 5 attempts failed with: error: unexpected argument '--preview' found
- CLI usage shown: himalaya message read --account <NAME> <ID>
- Tool wrapper reported exit_code 0 and status ok despite the CLI errors
- Command duration was 302ms; working directory was /private/tmp

## Concepts
- himalaya CLI
- email message reading
- command line argument error

## Files
- `/private/tmp`

_Importance: 3 · Confidence: 1_
