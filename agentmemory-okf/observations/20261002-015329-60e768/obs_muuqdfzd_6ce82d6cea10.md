---
type: file_write
title: Wrote dry-run argv[0] patch script for Hermes config
description: post_tool_call hook after writing /private/tmp/qc-dryrun.py
resource: agentmemory://observation/obs_muuqdfzd_6ce82d6cea10
tags: ["dry-run patch", "line-oriented text transform", "config file patching", "Hermes config", "argv[0] replacement", "file_write"]
timestamp: 2026-10-05T04:09:22.726134+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 5
confidence: 1
---
# Summary

Wrote a Python dry-run script that patches only the leading argv[0] token of 7 specific command entries in a Hermes YAML config, replacing bare python3 with /usr/bin/python3. The script validates each target block exists exactly once with exactly one command field, produces an in-memory patched copy, and asserts the unified diff touches exactly 7 command lines with no key/order/comment drift. It writes the result to /tmp/qc-dryrun-copy.yaml for review without modifying the live config at ~/.hermes/config.yaml.

## Facts
- Wrote 4874 bytes to /private/tmp/qc-dryrun.py
- Script targets exactly 7 unpinned commands: action, am, classify, session-merge, session-move, session-transfer, token-audit
- Replaces bare `python3` argv[0] with /usr/bin/python3 in command fields only
- Operates on ~/.hermes/config.yaml, writes dry-run copy to /tmp/qc-dryrun-copy.yaml, never touches live config
- Uses standard-library line-oriented transform (difflib, re, hashlib), no YAML parse/reserialize
- Asserts diff scope: exactly 7 removed and 7 added lines, all `command:` fields
- Write verified OK, dirs created, resolved path /private/tmp/qc-dryrun.py

## Concepts
- dry-run patch
- line-oriented text transform
- config file patching
- Hermes config
- argv[0] replacement

## Files
- `/private/tmp/qc-dryrun.py`

_Importance: 5 · Confidence: 1_
