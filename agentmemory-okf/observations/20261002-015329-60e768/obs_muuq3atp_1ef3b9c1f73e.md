---
type: file_write
title: Precondition audit script written for 7-command interpreter patch
description: Read-only Python script at /private/tmp/qc-pre.py
resource: agentmemory://observation/obs_muuq3atp_1ef3b9c1f73e
tags: ["precondition audit", "interpreter patch", "config.yaml", "Python script", "venv durability", "command interpreter", "file_write"]
timestamp: 2026-10-05T04:01:29.482885+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 4
confidence: 1
---
# Summary

A read-only precondition audit script was written to /private/tmp/qc-pre.py to validate config.yaml structure before applying a 7-command interpreter patch. It checks that each of the seven commands has exactly one config block with bare `python3` as argv[0], tallies interpreter usage across commands, verifies venv durability relative to the hermes-agent git worktree, and scans documentation for bare python3 references. The file was written successfully (4305 bytes, lint status ok).

## Facts
- Script written to /private/tmp/qc-pre.py (4305 bytes, verified, lint ok, dirs created)
- Audits ~/.hermes/config.yaml for exactly one block per command: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Verifies each command block uses bare `python3` as argv[0] and reports whitespace warnings
- Tallies interpreter usage: /usr/bin/python3, hermes-agent venv python3, bare python3, other interpreters
- Checks venv durability: whether ~/.hermes/hermes-agent/.venv sits inside the git worktree
- Scans .md docs in ~/.hermes/skills and /Volumes/alpha/sources/hermes-knowledge/skills for bare `python3` documentation

## Concepts
- precondition audit
- interpreter patch
- config.yaml
- Python script
- venv durability
- command interpreter

## Files
- `/private/tmp/qc-pre.py`

_Importance: 4 · Confidence: 1_
