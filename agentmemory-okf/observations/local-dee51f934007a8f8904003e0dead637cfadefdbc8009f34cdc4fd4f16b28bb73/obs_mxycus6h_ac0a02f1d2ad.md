---
type: CommandRun
title: Himalaya message read failed due to invalid --preview flag
description: Terminal command attempted to read email messages 369927 and 369928
resource: agentmemory://observation/obs_mxycus6h_ac0a02f1d2ad
tags: ["himalaya CLI email client", "command line argument validation", "commandrun"]
timestamp: 2026-12-22T07:01:08.777154+00:00
source: agentmemory
session_id: local-dee51f934007a8f8904003e0dead637cfadefdbc8009f34cdc4fd4f16b28bb73
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to read two email messages (IDs 369927 and 369928) using the himalaya CLI with an unsupported --preview flag. Both invocations failed with the same argument error, revealing that himalaya message read only accepts --account and the message ID as a positional argument.

## Facts
- Command attempted: cd /tmp && for id in 369927 369928; do echo "########## $id"; /opt/homebrew/bin/himalaya message read --account default --preview --no-headers $id 2>&1 | head -c 2500; echo; done
- Error returned: unexpected argument '--preview' found for himalaya message read
- Both message IDs 369927 and 369928 produced identical argument errors
- Correct usage shown: himalaya message read --account <NAME> <ID>
- Process exited with code 0 despite stderr error output

## Concepts
- himalaya CLI email client
- command line argument validation

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
