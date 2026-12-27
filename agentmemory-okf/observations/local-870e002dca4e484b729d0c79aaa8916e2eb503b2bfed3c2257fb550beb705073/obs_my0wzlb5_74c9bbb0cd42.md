---
type: CommandRun
title: Himalaya message read failed due to unsupported --no-headers flag
description: Attempted to read emails 114968 and 114954 via himalaya CLI
resource: agentmemory://observation/obs_my0wzlb5_74c9bbb0cd42
tags: ["himalaya CLI", "email read", "command line error", "commandrun"]
timestamp: 2026-12-24T02:00:17.825423+00:00
source: agentmemory
session_id: local-870e002dca4e484b729d0c79aaa8916e2eb503b2bfed3c2257fb550beb705073
importance: 3
confidence: 1
---
# Summary

The agent attempted to read two Gmail messages (IDs 114968 and 114954) using the himalaya CLI with an unsupported --no-headers flag. Both invocations failed because the installed himalaya version does not accept that argument. The agent will need to retry without the flag or use an alternative approach.

## Facts
- Command invoked himalaya message read for message IDs 114968 and 114954 with --account gmail
- The --no-headers flag is not supported by this version of himalaya
- Both reads failed with "error: unexpected argument '--no-headers' found"
- Tool exit code was 0 (piped through head, masking failure)

## Concepts
- himalaya CLI
- email read
- command line error

_Importance: 3 · Confidence: 1_
