---
type: CommandRun
title: himalaya message read rejected --preview flag
description: Terminal loop over four Gmail message IDs
resource: agentmemory://observation/obs_mxxitvub_d67054aeb8b4
tags: ["himalaya CLI", "command-line argument error", "Gmail", "commandrun"]
timestamp: 2026-12-21T17:00:38.387545+00:00
source: agentmemory
session_id: local-9c6fb80ca93ae9d36592e72aa02dbe52dca01b0a0984e5f20fb72201574c18b6
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read four Gmail messages using the himalaya CLI with an unsupported --preview flag. Each invocation returned an argument error because himalaya message read does not accept --preview. The wrapper terminal call reported success with exit code 0.

## Facts
- Command used /opt/homebrew/bin/himalaya message read --account gmail <ID> --preview for IDs 114842, 114841, 114831, 114834
- All four attempts failed with error: unexpected argument '--preview' found
- Correct usage per error output: himalaya message read --account <NAME> <ID>
- Terminal tool exit code was 0 and status ok despite command errors
- Task ID: cron:4146a8cc1cca:47ae7d6da02f4e04bbdc27afde41d2db

## Concepts
- himalaya CLI
- command-line argument error
- Gmail

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
