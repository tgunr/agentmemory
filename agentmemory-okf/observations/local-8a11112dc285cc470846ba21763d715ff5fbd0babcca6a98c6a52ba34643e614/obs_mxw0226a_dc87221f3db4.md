---
type: CommandRun
title: Screencapture command saved PNG to /tmp
description: Terminal command executed via post_tool_call hook
resource: agentmemory://observation/obs_mxw0226a_dc87221f3db4
tags: ["screenshot capture", "macOS screencapture", "terminal command execution", "commandrun"]
timestamp: 2026-12-20T15:27:20.962447+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 3
confidence: 1
---
# Summary

A terminal command captured a screen screenshot silently (-x flag) and saved it as a PNG file in /tmp. The subsequent ls command confirmed the file exists at /tmp/hermes-shot-46181.png with a size of 7,080,006 bytes owned by davec:wheel. The operation completed successfully in 683 ms with exit code 0.

## Facts
- Command: screencapture -x /tmp/hermes-shot-$$.png 2>& ls -la /tmp/hermes-shot-*.png | tail -3
- Tool name: terminal
- Exit code: 0
- Output file: /tmp/hermes-shot-46181.png
- File size: 7080006 bytes (~7 MB)
- File owner: davec:wheel
- Duration: 683 ms
- Task ID: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614

## Concepts
- screenshot capture
- macOS screencapture
- terminal command execution

## Files
- `/tmp/hermes-shot-46181.png`

_Importance: 3 · Confidence: 1_
