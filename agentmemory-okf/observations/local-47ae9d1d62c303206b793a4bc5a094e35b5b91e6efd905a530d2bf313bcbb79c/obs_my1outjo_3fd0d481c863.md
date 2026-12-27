---
type: Error
title: himalaya message read rejected --no-headers flag
description: Attempted to read 4 Gmail messages in a loop
resource: agentmemory://observation/obs_my1outjo_3fd0d481c863
tags: ["himalaya CLI", "email reading", "error"]
timestamp: 2026-12-24T15:00:24.468207+00:00
source: agentmemory
session_id: local-47ae9d1d62c303206b793a4bc5a094e35b5b91e6efd905a530d2bf313bcbb79c
importance: 3
confidence: 1
---
# Summary

A cron task tried to read four Gmail messages using himalaya with an unsupported --no-headers flag, causing each read to fail. The flag must be removed or the output piped/filtered separately to read message bodies.

## Facts
- Command ran in /tmp with cwd /private/tmp
- Attempted message IDs: 114990, 114973, 114991, 114980
- Flag --no-headers is not supported by himalaya message read
- Correct usage is: himalaya message read --account <NAME> <ID>
- All four reads failed; loop exited 0

## Concepts
- himalaya CLI
- email reading

_Importance: 3 · Confidence: 1_
