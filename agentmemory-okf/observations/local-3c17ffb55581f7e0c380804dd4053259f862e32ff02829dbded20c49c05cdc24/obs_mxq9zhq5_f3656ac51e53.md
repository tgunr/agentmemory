---
type: discovery
title: Audit harness for reveal-in-finder path handling
description: Python script to test security and edge cases in path resolution
resource: agentmemory://observation/obs_mxq9zhq5_f3656ac51e53
tags: ["path traversal", "command injection", "unicode normalization", "symlink attack", "security audit harness", "discovery"]
timestamp: 2026-12-16T15:18:40.253510+00:00
source: agentmemory
session_id: local-3c17ffb55581f7e0c380804dd4053259f862e32ff02829dbded20c49c05cdc24
importance: 7
confidence: 1
---
# Summary

An audit harness was created to systematically probe the `reveal-in-finder` tool. It tests various edge cases including command injection via filenames, symlink escapes, and directory traversal to ensure robust path handling.

## Facts
- The script tests `~/.local/bin/reveal-in-finder` for path injection and traversal vulnerabilities.
- Test cases include shell metacharacters, unicode NFC/NFD normalization, symlink escapes, and dot-dot traversal.
- It uses both CLI (`subprocess`) and direct API (`importlib`) calls to validate behavior.
- The audit environment is isolated in `/tmp/reveal-audit`.

## Concepts
- path traversal
- command injection
- unicode normalization
- symlink attack
- security audit harness

## Files
- `~/.local/bin/reveal-in-finder`

_Importance: 7 · Confidence: 1_
