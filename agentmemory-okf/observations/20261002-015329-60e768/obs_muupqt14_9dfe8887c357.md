---
type: file_write
title: Write blocked: stale file protection prevents overwrite of /tmp/qc-seven.py
description: post_tool_call hook for write_file; target file exists but task lacks full current content
resource: agentmemory://observation/obs_muupqt14_9dfe8887c357
tags: ["stale write protection", "file overwrite guard", "read-before-write requirement", "non-executing script analysis", "file_write"]
timestamp: 2026-10-05T03:51:46.548354+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A write_file call to /tmp/qc-seven.py was rejected by the stale-write guard because the task had not read the file's complete current content. The file remains unmodified. The agent must read every page of the existing file, merge the intended changes, and reissue write_file, or use patch for targeted edits. The blocked content is a non-executing Python compatibility audit script for seven Hermes commands.

## Facts
- Tool: write_file targeting /tmp/qc-seven.py (resolved to /private/tmp/qc-seven.py)
- Error: stale_write_blocked — refused to overwrite because current disk content was never fully read by this task
- File was NOT modified; no changes were written
- Required remediation: read file with read_file (every page), merge changes, then retry write_file; prefer patch for small targeted edits
- Blocked content is a Python audit script for 7 unpinned commands: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Script performs strictly non-executing compatibility analysis: no command execution, in-memory compile(), importlib.util.find_spec for module resolution without importing

## Concepts
- stale write protection
- file overwrite guard
- read-before-write requirement
- non-executing script analysis

## Files
- `/tmp/qc-seven.py`

_Importance: 5 · Confidence: 1_
