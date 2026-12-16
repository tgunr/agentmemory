---
type: CommandRun
title: Failed himalaya message read command
description: Attempted to read a specific message by ID
resource: agentmemory://observation/obs_mts36u8a_34aa254cd7ab
tags: ["CLI argument syntax", "himalaya CLI", "commandrun"]
timestamp: 2026-09-08T03:05:08.740045+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260907_220042
importance: 2
confidence: 1
---
# Summary

The attempt to read a message using the --id flag failed because the himalaya CLI expects the ID as a positional argument rather than a flagged one. The error message provides the correct syntax for subsequent attempts.

## Facts
- Command used: himalaya message read --account default --id 112108
- Command failed due to incorrect argument syntax
- Correct usage: himalaya message read <--account <NAME>> <ID>...

## Concepts
- CLI argument syntax
- himalaya CLI

_Importance: 2 · Confidence: 1_
