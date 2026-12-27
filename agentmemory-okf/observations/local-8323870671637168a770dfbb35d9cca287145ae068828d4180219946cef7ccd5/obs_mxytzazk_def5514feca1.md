---
type: CommandRun
title: Himalaya message read failed: unsupported --preview flag
description: Attempted to read email message 369931
resource: agentmemory://observation/obs_mxytzazk_def5514feca1
tags: ["himalaya CLI", "email reading", "commandrun"]
timestamp: 2026-12-22T15:00:33.248489+00:00
source: agentmemory
session_id: local-8323870671637168a770dfbb35d9cca287145ae068828d4180219946cef7ccd5
importance: 3
confidence: 1
---
# Summary

An attempt to read email message 369931 via the himalaya CLI failed because the --preview flag is not supported by this version. The --no-headers flag may also be unsupported. The read should be retried using the documented usage without unsupported flags.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default --preview --no-headers 369931
- Error: unexpected argument '--preview' found
- Supported usage: himalaya message read --account <NAME> <ID>
- Message ID targeted: 369931
- Exit code reported 0 despite error in output

## Concepts
- himalaya CLI
- email reading

_Importance: 3 · Confidence: 1_
