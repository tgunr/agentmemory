---
type: file_edit
title: Add --force flag to bypass manifest guard in claude_to_okf.py
description: Modified /Users/davec/.hermes/scripts/claude_to_okf.py via patch replace mode
resource: agentmemory://observation/obs_mtj6ahl5_1a22ab360af2
tags: ["command-line flag", "manifest guard", "duplicate detection", "force import", "file_edit"]
timestamp: 2026-09-01T21:22:02.244774+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 5
confidence: 1
---
# Summary

A patch edited claude_to_okf.py to add --force support. When --force is set, imported_ids is skipped (empty set) and a message confirms the manifest guard was bypassed, allowing re-import of conversations already present in the manifest.

## Facts
- Changed: already = set() if args.force else imported_ids(load_manifest())
- Added: elif args.force: print("manifest guard bypassed (--force)")
- Lint status: ok
- resolved_path: /Users/davec/.hermes/scripts/claude_to_okf.py

## Concepts
- command-line flag
- manifest guard
- duplicate detection
- force import

## Files
- `/Users/davec/.hermes/scripts/claude_to_okf.py`

_Importance: 5 · Confidence: 1_
