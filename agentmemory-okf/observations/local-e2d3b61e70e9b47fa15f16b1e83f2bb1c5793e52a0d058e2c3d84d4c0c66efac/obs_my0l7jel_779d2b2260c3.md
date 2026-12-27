---
type: CommandRun
title: himalaya message read failed with unsupported --no-headers flag
description: Attempting to read gmail message 114954 (VoIP low balance)
resource: agentmemory://observation/obs_my0l7jel_779d2b2260c3
tags: ["himalaya CLI", "email reading", "commandrun"]
timestamp: 2026-12-23T20:30:33.213486+00:00
source: agentmemory
session_id: local-e2d3b61e70e9b47fa15f16b1e83f2bb1c5793e52a0d058e2c3d84d4c0c66efac
importance: 2
confidence: 1
---
# Summary

The command attempted to read a VoIP low balance email from the gmail account via himalaya CLI, but failed because the --no-headers flag is not a supported argument for himalaya message read. The correct invocation is simply "himalaya message read --account gmail 114954".

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 114954 --no-headers
- Exit code 0 but output contained error: unexpected argument '--no-headers' found
- himalaya message read usage: himalaya message read --account <NAME> <ID> (no --no-headers option)
- Target message: gmail account, ID 114954, subject VoIP low balance

## Concepts
- himalaya CLI
- email reading

_Importance: 2 · Confidence: 1_
