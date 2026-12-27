---
type: CommandRun
title: Himalaya message read rejected --preview flag
description: Terminal command attempted to read message 370019 with an unsupported himalaya option
resource: agentmemory://observation/obs_mxzwjyvf_0b7d4e764247
tags: ["Himalaya CLI", "message read", "CLI argument validation", "shell pipe and head", "commandrun"]
timestamp: 2026-12-23T09:00:22.731007+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 2
confidence: 1
---
# Summary

The command tried to read mailbox message 370019 for the default account using himalaya with a --preview flag that the installed CLI does not accept. The CLI rejected the flag and displayed its usage, while the terminal wrapper still reported success because of the pipeline. This indicates the --preview option is invalid for this himalaya message read invocation and an alternative approach or syntax is needed.

## Facts
- Command attempted: /opt/homebrew/bin/himalaya message read 370019 --account default --preview 2>&1 | head -60
- Himalaya CLI returned an error: unexpected argument '--preview' found
- CLI suggested passing '--preview' as a value using '-- --preview'
- Himalaya usage shown: himalaya message read --account <NAME> <ID>
- Terminal tool reported status ok and exit_code 0 even though the himalaya command emitted an error, likely due to the pipe to head

## Concepts
- Himalaya CLI
- message read
- CLI argument validation
- shell pipe and head

_Importance: 2 · Confidence: 1_
