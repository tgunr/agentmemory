---
type: CommandRun
title: himalaya message read failed due to invalid --no-headers flag
description: Attempted to read email 114990 from gmail account
resource: agentmemory://observation/obs_my1qzupx_6317dee17f4f
tags: ["himalaya CLI", "email reading", "commandrun"]
timestamp: 2026-12-24T16:00:18.501360+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to read email message 114990 from the gmail account using himalaya, but failed because the --no-headers flag is not supported by this version of himalaya. The correct usage is himalaya message read --account <NAME> <ID> without that flag.

## Facts
- Command: himalaya message read 114990 --account gmail --no-headers
- Error: unexpected argument '--no-headers' found
- Valid usage: himalaya message read --account <NAME> <ID>
- Message ID attempted: 114990
- Account: gmail

## Concepts
- himalaya CLI
- email reading

_Importance: 3 · Confidence: 1_
