---
type: CommandRun
title: himalaya envelope list failed: unknown --folder flag
description: Attempted to list INBOX envelopes via himalaya CLI
resource: agentmemory://observation/obs_my0qjzeu_506e350721e7
tags: ["himalaya CLI", "email envelope listing", "commandrun"]
timestamp: 2026-12-23T23:00:11.910189+00:00
source: agentmemory
session_id: local-f9017372f373708e5767e03d8ff062c6f9f9c245f3fa25a2de2633c1188b58ab
importance: 3
confidence: 1
---
# Summary

The himalaya envelope list command was invoked with --folder INBOX, but this version of himalaya does not accept a --folder option, causing an "unexpected argument" error. The correct invocation must omit --folder or use the supported folder selection mechanism.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 25
- Error: unexpected argument '--folder' found
- Usage indicates only --account <NAME> is supported for envelope list
- Exit code 0 (stderr captured via 2>&1)

## Concepts
- himalaya CLI
- email envelope listing

_Importance: 3 · Confidence: 1_
