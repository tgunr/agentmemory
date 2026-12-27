---
type: CommandRun
title: himalaya message read fails with invalid --preview flag
description: Terminal command attempted to read 3 gmail messages via himalaya CLI
resource: agentmemory://observation/obs_my0fujfh_18175c24ced0
tags: ["CLI email client", "himalaya", "command line argument error", "commandrun"]
timestamp: 2026-12-23T18:00:28.637875+00:00
source: agentmemory
session_id: local-808cb8fe611cab1cdca7ff395aa7d97c6dfbcdacc508ccb34a432b893b6019f9
importance: 2
confidence: 1
---
# Summary

A shell loop attempted to preview three email messages using himalaya CLI, but the --preview flag is not supported by himalaya message read. The tool printed usage guidance for each message ID instead of message content. This indicates a syntax mismatch between the intended command and the actual himalaya CLI interface.

## Facts
- Command read message IDs 114954, 114935, and 114926 using account gmail
- All three invocations failed with: error: unexpected argument '--preview' found
- himalaya message read usage is: himalaya message read --account <NAME> <ID>
- Exit code was 0 despite the per-message errors
- Command ran in home directory with a 150 second timeout

## Concepts
- CLI email client
- himalaya
- command line argument error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
