---
type: CommandRun
title: Himalaya message read failed: unsupported --preview flag
description: Attempted to preview two iCloud messages (IDs 369973, 369972)
resource: agentmemory://observation/obs_mxyy9dgb_2b508d705dd0
tags: ["himalaya CLI", "email reading", "iCloud mail", "commandrun"]
timestamp: 2026-12-22T17:00:21.467545+00:00
source: agentmemory
session_id: local-8bad606a4ee693f80ca5c88ab2f194556e83f3173fff86b69444d62bf8a6ca8f
importance: 2
confidence: 1
---
# Summary

A cron task attempted to read two iCloud messages using himalaya with a --preview flag, but that flag is not supported by the installed himalaya version. The command must be retried without --preview to fetch full message content.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default <id> --preview
- Flag --preview is not supported by this himalaya version; usage is `himalaya message read --account <NAME> <ID>`
- Message IDs attempted: 369973 and 369972
- Both invocations failed with "unexpected argument '--preview' found"

## Concepts
- himalaya CLI
- email reading
- iCloud mail

_Importance: 2 · Confidence: 1_
