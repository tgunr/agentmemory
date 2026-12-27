---
type: file_write
title: Wrote debug script for Hermes quick_commands and skill shims
description: Python script dumped to /tmp/dbg_apply_qc.py to inspect Hermes config quick_commands and skill shims
resource: agentmemory://observation/obs_mu77aant_b743dbff43bf
tags: ["Hermes quick_commands configuration", "skill shims", "debug script", "file_write"]
timestamp: 2026-09-18T16:56:21.112019+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 5
confidence: 1
---
# Summary

A Python debugging script was written to /tmp/dbg_apply_qc.py. It scans Hermes configuration files for quick_commands entries (apply, apply-show, classify, optimize, route), locates skill SKILL.md shims, inspects .optimize_last.json, and prints relevant environment variables. The file was written successfully with 1742 bytes and passed lint verification.

## Facts
- Tool: write_file
- Target path: /tmp/dbg_apply_qc.py (resolved: /private/tmp/dbg_apply_qc.py)
- Bytes written: 1742
- Directories created: true
- Verified: true
- Lint status: ok
- Script inspects config.yaml files in /Users/davec/.hermes and /Users/davec/.hermes/profiles
- Script checks quick_commands for keys: apply, apply-show, classify, optimize, route
- Script checks skill shims for SKILL.md under /Users/davec/.hermes/skills
- Script reads .optimize_last.json and prints HERMES_HOME/HERMES_PROFILE environment

## Concepts
- Hermes quick_commands configuration
- skill shims
- debug script

## Files
- `/tmp/dbg_apply_qc.py`

_Importance: 5 · Confidence: 1_
