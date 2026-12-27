---
type: CommandRun
title: Himalaya envelope list rejected --output flag
description: Terminal command attempted to list mail envelopes with JSON output
resource: agentmemory://observation/obs_my1wcizp_e220d806a37a
tags: ["himalaya CLI", "mail envelope listing", "CLI argument error", "--page-size", "commandrun"]
timestamp: 2026-12-24T18:30:07.909681+00:00
source: agentmemory
session_id: local-e379f14d4ddd031abf5a350cd30842f8e6780c4e7d73dc8ac0ac91379f3a66d6
importance: 2
confidence: 1
---
# Summary

A terminal call tried to list mail envelopes with himalaya using `-s 20` and `--output json`. The CLI rejected `--output` and printed usage requiring `--account` and `--page-size`. The tool still reported success metadata, so the issue is an invalid command-line argument rather than a tool execution failure.

## Facts
- Ran `/opt/homebrew/bin/himalaya envelope list --account default -s 20 --output json 2>&1 | tail -50` in a terminal call.
- Himalaya returned `error: unexpected argument '--output' found` and displayed usage: `himalaya envelope list --account <NAME> --page-size <N>`.
- The usage form uses `--page-size` instead of `-s 20` and does not show `--output json`; the tool metadata reported status ok, is_error false, exit_code 0, duration_ms 198.

## Concepts
- himalaya CLI
- mail envelope listing
- CLI argument error
- --page-size

_Importance: 2 · Confidence: 1_
