---
type: file_write
title: Wrote ground-truth config verification script to /private/tmp/qc-check.py
description: Post-tool output from write_file hook; 4168 bytes written, lint ok
resource: agentmemory://observation/obs_muuqewip_d5dc76252fb4
tags: ["config verification", "dry-run diff", "YAML config", "ground-truth check", "argv0 substitution", "file_write"]
timestamp: 2026-10-05T04:10:30.813142+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

A Python verification script was written to /private/tmp/qc-check.py to ground-truth check a dry-run copy against the live Hermes config. It diffs the two YAML files line by line, classifies each changed line, verifies exactly 7 command blocks were modified with only an argv[0] substitution (python3 to /usr/bin/python3), and checks post-patch invariants (15 /usr/bin/python3 commands, 3 venv python3 commands, no duplicate block names). The file was successfully written and lint passed.

## Facts
- File written: /private/tmp/qc-check.py (4168 bytes)
- Script compares ~/.hermes/config.yaml (live) against /tmp/qc-dryrun-copy.yaml (dry-run copy)
- Diffs line by line with difflib.unified_diff and prints every changed line in full
- Asserts exactly 7 removed and 7 added lines; only permitted change is argv[0]: python3 -> /usr/bin/python3
- Covers 7 command names: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Post-patch invariants on copy: expect 15 occurrences of /usr/bin/python3 and 3 of the hermes venv python3
- Write operation verified, directories created, lint status ok

## Concepts
- config verification
- dry-run diff
- YAML config
- ground-truth check
- argv0 substitution

## Files
- `/private/tmp/qc-check.py`
- `~/.hermes/config.yaml`
- `/tmp/qc-dryrun-copy.yaml`

_Importance: 5 · Confidence: 1_
