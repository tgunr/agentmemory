---
type: Error
title: himalaya message read fails with unsupported --preview flag
description: Terminal command attempted to read 6 email messages via himalaya CLI
resource: agentmemory://observation/obs_mxws1tkt_ac82454c034e
tags: ["himalaya CLI", "command line argument error", "email client", "error"]
timestamp: 2026-12-21T04:30:59.069110+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 3
confidence: 1
---
# Summary

A shell loop attempted to read six email messages using himalaya's message read command with an unsupported --preview flag. Every invocation returned the same CLI argument error, indicating the flag does not exist in this version of himalaya. The terminal wrapper reported success (exit_code 0) even though the underlying email reads all failed.

## Facts
- Command ran at /opt/homebrew/bin/himalaya with account 'default' for message IDs 369800, 369766, 369793, 369760, 369815, 369812
- All 6 attempts failed with: error: unexpected argument '--preview' found
- himalaya message read usage is: himalaya message read --account <NAME> <ID> (no --preview flag supported)
- Terminal tool exit code was 0 despite all himalaya subcommands erroring
- Command duration was 128ms, task_id: cron:4146a8cc1cca:218a9ed98260403092a46d69fd7c271e

## Concepts
- himalaya CLI
- command line argument error
- email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
