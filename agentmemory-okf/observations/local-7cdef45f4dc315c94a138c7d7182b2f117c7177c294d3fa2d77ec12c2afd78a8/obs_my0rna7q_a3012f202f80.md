---
type: CommandRun
title: himalaya message read failed due to unsupported --preview flag
description: Attempted to read 3 emails (IDs 370073, 114954, 114935) across default and gmail accounts
resource: agentmemory://observation/obs_my0rna7q_a3012f202f80
tags: ["himalaya CLI", "email reading", "commandrun"]
timestamp: 2026-12-23T23:30:45.494643+00:00
source: agentmemory
session_id: local-7cdef45f4dc315c94a138c7d7182b2f117c7177c294d3fa2d77ec12c2afd78a8
importance: 2
confidence: 1
---
# Summary

The attempt to preview three emails failed because himalaya's message read subcommand does not accept a --preview flag. The correct invocation omits --preview and passes only the account and message ID. The emails still need to be read with the corrected command.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default --preview 370073 (and two gmail calls)
- Error: unexpected argument '--preview' found; usage is himalaya message read --account NAME ID
- No emails were actually read; all three invocations failed identically
- Exit code 0 reported by wrapper despite CLI errors in output

## Concepts
- himalaya CLI
- email reading

_Importance: 2 · Confidence: 1_
