---
type: file_write
title: Write debug probe script for quick command args substitution
description: Created /tmp/dbg_probe.py to test substitute_quick_command_args shell tail behavior
resource: agentmemory://observation/obs_mu73s9h3_c46efd3299ea
tags: ["quick command args substitution", "shell escaping", "subprocess probing", "file_write"]
timestamp: 2026-09-18T15:18:20.918003+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A debug Python script was written to probe how substitute_quick_command_args transforms shell command tails before subprocess execution. It exercises quoting variations ($1, $@) with arguments containing shell metacharacters to verify safe argument substitution behavior.

## Facts
- Wrote 802 bytes to /tmp/dbg_probe.py (resolved to /private/tmp/dbg_probe.py); lint status ok
- Script imports hermes_cli.quick_command_args.substitute_quick_command_args as sub
- Tests shell tails "$1", "$@", "'$1'" against args including PROMPT with whoami, $HOME, quoted text, and @url:`x`
- Results written to /tmp/dbg_probe.out

## Concepts
- quick command args substitution
- shell escaping
- subprocess probing

## Files
- `/tmp/dbg_probe.py`

_Importance: 5 · Confidence: 1_
