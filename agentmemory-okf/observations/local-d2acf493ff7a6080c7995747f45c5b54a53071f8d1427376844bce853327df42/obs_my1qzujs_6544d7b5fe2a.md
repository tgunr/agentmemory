---
type: CommandRun
title: himalaya message read failed due to unsupported --no-headers flag
description: Cron task attempting to read Gmail message 114993
resource: agentmemory://observation/obs_my1qzujs_6544d7b5fe2a
tags: ["himalaya CLI", "email automation", "commandrun"]
timestamp: 2026-12-24T16:00:18.280049+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 3
confidence: 1
---
# Summary

A cron task attempted to read Gmail message 114993 using himalaya CLI, but the --no-headers flag is not supported by this version of himalaya. The command needs to be adjusted to remove the unsupported flag.

## Facts
- Command: himalaya message read 114993 --account gmail --no-headers
- Error: unexpected argument '--no-headers' found
- Exit code: 0 (tool wrapper), but himalaya itself errored
- Message ID attempted: 114993
- Account: gmail

## Concepts
- himalaya CLI
- email automation

_Importance: 3 · Confidence: 1_
