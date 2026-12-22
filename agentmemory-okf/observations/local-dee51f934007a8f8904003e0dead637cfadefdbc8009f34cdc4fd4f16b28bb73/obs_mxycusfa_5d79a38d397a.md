---
type: CommandRun
title: himalaya message read fails with invalid --preview flag
description: Terminal command attempted to read 5 Gmail messages via himalaya CLI
resource: agentmemory://observation/obs_mxycusfa_5d79a38d397a
tags: ["CLI command error", "himalaya email client", "invalid argument flag", "commandrun"]
timestamp: 2026-12-22T07:01:09.094381+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 3
confidence: 1
---
# Summary

A terminal loop attempted to read five Gmail messages using the himalaya email CLI, but every invocation errored because --preview is not a valid argument for `himalaya message read`. The subcommand only accepts --account and a message ID, so the flag must be removed to retrieve message content. This is a CLI syntax mismatch requiring correction before email extraction can proceed.

## Facts
- Command targeted himalaya CLI at /opt/homebrew/bin/himalaya to read message IDs 114842, 114841, 114834, 114883, 114837
- All 5 attempts failed with: error: unexpected argument '--preview' found
- Correct usage per CLI help: himalaya message read --account <NAME> <ID>
- Tool-level exit code was 0 despite per-message command errors; duration 261ms
- Account specified was gmail; flag --no-headers was also included

## Concepts
- CLI command error
- himalaya email client
- invalid argument flag

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
