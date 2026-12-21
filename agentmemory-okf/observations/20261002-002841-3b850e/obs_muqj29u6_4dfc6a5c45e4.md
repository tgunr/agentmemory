---
type: CommandRun
title: Terminal command blocked: dangerous heredoc script execution
description: Post-tool-call hook attempted to run Python inline script via heredoc; blocked by safety policy
resource: agentmemory://observation/obs_muqj29u6_4dfc6a5c45e4
tags: ["sidecar metadata merge", "heredoc script execution", "single-query mode approval policy", "commandrun"]
timestamp: 2026-10-02T05:33:39.532457+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 4
confidence: 1
---
# Summary

A terminal command running an inline Python heredoc to test imgtagplus sidecar merge behavior was blocked by the safety system because script execution via heredoc is considered dangerous in single-query mode when no user is present to approve it. No test code executed, so no behavioral data about write_tag_sidecar was gathered. An alternative approach avoiding heredoc execution is needed.

## Facts
- Command attempted: PYTHONPATH=/Users/davec/Desktop/DXF/imgtagplus-fork .venv/bin/python - <<'EOF' Python script
- Exit code: -1
- Error reason: BLOCKED - script execution via heredoc flagged as dangerous in single-query mode without user approval
- Config hint: To allow dangerous commands in single-query mode, set approvals.single_query_mode: approve in config.yaml
- Script intent: Test whether write_tag_sidecar(merge=True) preserves a bare-string user_deletions entry and whether deletion suppression works

## Concepts
- sidecar metadata merge
- heredoc script execution
- single-query mode approval policy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
