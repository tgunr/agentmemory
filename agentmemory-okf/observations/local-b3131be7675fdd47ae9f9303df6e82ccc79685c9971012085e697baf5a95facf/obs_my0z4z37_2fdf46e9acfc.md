---
type: CommandRun
title: Himalaya email read failed due to unsupported --preview flag
description: Attempted to read 4 Gmail messages with invalid flag
resource: agentmemory://observation/obs_my0z4z37_2fdf46e9acfc
tags: ["himalaya CLI", "email reading", "CLI usage error", "commandrun"]
timestamp: 2026-12-24T03:00:28.195420+00:00
source: agentmemory
session_id: local-b3131be7675fdd47ae9f9303df6e82ccc79685c9971012085e697baf5a95facf
importance: 3
confidence: 1
---
# Summary

A cron-triggered command tried to preview four Gmail messages using himalaya with an unsupported --preview flag. Every read failed with a usage error, so no email content was obtained. The flag must be dropped or replaced with a supported option.

## Facts
- Command attempted to read message IDs 114971, 114967, 114954, 114935 via himalaya CLI
- --preview flag is not supported by himalaya message read
- Correct usage is `himalaya message read --account <NAME> <ID>`
- No message content was retrieved because all four reads errored

## Concepts
- himalaya CLI
- email reading
- CLI usage error

_Importance: 3 · Confidence: 1_
