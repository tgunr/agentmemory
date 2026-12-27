---
type: CommandRun
title: Himalaya envelope list failed due to unsupported --folder flag
description: Attempted to list Gmail INBOX envelopes with --folder and --page-size flags
resource: agentmemory://observation/obs_my43nix0_de9b431cd099
tags: ["himalaya CLI", "email envelope listing", "command line argument error", "commandrun"]
timestamp: 2026-12-26T07:30:10.692165+00:00
source: agentmemory
session_id: local-fb073e97ef326e936590d48a6819a6158312905e215d17e10d85574fbf962484
importance: 3
confidence: 1
---
# Summary

The himalaya CLI envelope list command rejected the --folder flag as an unexpected argument. The tool's supported usage only accepts --account, suggesting folder selection may require a different subcommand or syntax.

## Facts
- Command: himalaya envelope list --account gmail --folder INBOX --page-size 25
- Error: unexpected argument '--folder' found
- Usage: himalaya envelope list --account <NAME>
- Exit code 0 but output contains error message

## Concepts
- himalaya CLI
- email envelope listing
- command line argument error

_Importance: 3 · Confidence: 1_
