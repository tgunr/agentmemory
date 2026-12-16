---
type: Error
title: Command Execution Blocked
description: Approval guard rejected complex shell command
resource: agentmemory://observation/obs_mxones3x_ea871ae28a67
tags: ["command length limit", "approval guard", "file creation via heredoc", "error"]
timestamp: 2026-12-15T11:58:56.205777+00:00
source: agentmemory
session_id: local-20ba62804c6a97c0e92dba227197edb88747b27537c6cf690809421c65123e5f
importance: 5
confidence: 1
---
# Summary

The agent attempted to create a complex audit script via a single shell command, but the command was blocked by the system's safety guard due to its length and complexity. The agent must now split the task into smaller commands or use a different method to write the file.

## Facts
- The command attempted to write a large Python script (gen_audit.py) using a heredoc (cat > ... << 'PY')
- The error message indicates the command was too long/complex for the approval guard to process
- The script was intended to perform an audit of design assets, checking for SHA256 consistency, visual risk codes (A/L/C/D), and duplicate content

## Concepts
- command length limit
- approval guard
- file creation via heredoc

## Files
- `gen_audit.py`
- `audit/inventory_raw.json`
- `audit/pixel_stats.json`
- `audit/browser_render.json`
- `audit/designs.html`

_Importance: 5 · Confidence: 1_
