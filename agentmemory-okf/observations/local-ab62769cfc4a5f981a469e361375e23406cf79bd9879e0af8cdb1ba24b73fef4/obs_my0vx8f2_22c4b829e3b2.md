---
type: CommandRun
title: Himalaya message read failed: --no-headers unsupported
description: Attempted to read emails 114954 and 114968 via himalaya CLI
resource: agentmemory://observation/obs_my0vx8f2_22c4b829e3b2
tags: ["himalaya CLI", "email reading", "CLI flag compatibility", "commandrun"]
timestamp: 2026-12-24T01:30:28.190775+00:00
source: agentmemory
session_id: local-ab62769cfc4a5f981a469e361375e23406cf79bd9879e0af8cdb1ba24b73fef4
importance: 2
confidence: 1
---
# Summary

The command attempted to read two Gmail messages but failed because --no-headers is not a recognized argument in this himalaya version. Both message reads errored identically; no message content was retrieved. The flag must be removed or replaced with a supported option.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail --no-headers <id>
- Flag --no-headers is not supported by this himalaya version
- Affected message IDs: 114954 and 114968
- Usage is: himalaya message read --account <NAME> <ID>
- Exit code 0 despite errors printed to stderr

## Concepts
- himalaya CLI
- email reading
- CLI flag compatibility

_Importance: 2 · Confidence: 1_
