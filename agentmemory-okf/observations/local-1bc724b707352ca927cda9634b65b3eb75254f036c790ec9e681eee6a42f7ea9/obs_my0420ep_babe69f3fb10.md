---
type: CommandRun
title: Himalaya message read failed on unsupported --no-headers flag
description: Terminal command attempted to read five iCloud message IDs via himalaya
resource: agentmemory://observation/obs_my0420ep_babe69f3fb10
tags: ["himalaya CLI", "iCloud mail", "unsupported command-line flag", "shell loop", "commandrun"]
timestamp: 2026-12-23T12:30:21.841080+00:00
source: agentmemory
session_id: local-1bc724b707352ca927cda9634b65b3eb75254f036c790ec9e681eee6a42f7ea9
importance: 3
confidence: 1
---
# Summary

The command tried to read several iCloud messages in a shell loop but the installed himalaya CLI rejected the --no-headers option. Because the tool reported ok and exit_code 0, the errors were hidden at the top-level tool result, so the actual message contents were not retrieved.

## Facts
- Command ran with cwd /private/tmp and used /opt/homebrew/bin/himalaya message read --account default for IDs 370020, 370019, 370023, 370038, and 370037.
- Each message read failed with error: unexpected argument '--no-headers' found, and himalaya suggested using -- --no-headers to pass it as a value.
- Himalaya usage shown: himalaya message read --account <NAME> <ID>.
- Tool status was ok with exit_code 0 despite the per-message errors; output duration was 389 ms.

## Concepts
- himalaya CLI
- iCloud mail
- unsupported command-line flag
- shell loop

_Importance: 3 · Confidence: 1_
