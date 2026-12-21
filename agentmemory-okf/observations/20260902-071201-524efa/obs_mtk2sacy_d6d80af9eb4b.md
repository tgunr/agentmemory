---
type: CommandRun
title: Removed cwd path from Hermes config.yaml
description: post_tool_call terminal hook executed Python regex edit
resource: agentmemory://observation/obs_mtk2sacy_d6d80af9eb4b
tags: ["YAML config editing", "regex line removal", "path sanitization", "commandrun"]
timestamp: 2026-09-02T12:31:40.397824+00:00
source: agentmemory
session_id: 20260902_071201_524efa
importance: 5
confidence: 1
---
# Summary

A post_tool_call terminal command ran a Python script to sanitize ~/.hermes/config.yaml by deleting the user-specific cwd path '/Users/davec' indented under terminal:. The regex matched exactly one line, which was removed and the file was rewritten successfully, indicating the targeted user-specific configuration entry was purged.

## Facts
- Python script read ~/.hermes/config.yaml and removed exactly one line matching '  cwd: /Users/davec' under the terminal: key
- Regex used: (?m)^  cwd: /Users/davec\s*$\n? with count=1
- Result: removed lines: 1, written OK, exit_code: 0
- File write occurred only because exactly one line matched (n == 1)

## Concepts
- YAML config editing
- regex line removal
- path sanitization

## Files
- `~/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
