---
type: Error
title: Himalaya message read failed: unsupported --no-headers flag
description: Attempted to read 5 default-account emails (IDs 370099, 370105, 370119, 370127, 370156)
resource: agentmemory://observation/obs_my1outqu_b44d95b64771
tags: ["himalaya CLI", "email retrieval", "unsupported flag", "error"]
timestamp: 2026-12-24T15:00:24.726846+00:00
source: agentmemory
session_id: local-47ae9d1d62c303206b793a4bc5a094e35b5b91e6efd905a530d2bf313bcbb79c
importance: 3
confidence: 1
---
# Summary

A cron task attempted to read five emails from the default himalaya account using an unsupported --no-headers flag, causing every message read to fail. The flag must be removed or replaced with a supported option to retrieve email bodies.

## Facts
- Command: himalaya message read --account default <id> --no-headers
- Flag --no-headers is not supported by this himalaya version; CLI usage is "himalaya message read --account <NAME> <ID>"
- All five IDs (370099, 370105, 370119, 370127, 370156) failed with "unexpected argument '--no-headers' found"
- Exit code 0 (shell loop completed), but each himalaya invocation errored

## Concepts
- himalaya CLI
- email retrieval
- unsupported flag

_Importance: 3 · Confidence: 1_
