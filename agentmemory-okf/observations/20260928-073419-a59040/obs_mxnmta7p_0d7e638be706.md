---
type: Error
title: Python regex compilation error in security scan
description: Failed execution of credential scanning script via terminal
resource: agentmemory://observation/obs_mxnmta7p_0d7e638be706
tags: ["regex PatternError", "inline flags", "credential scanning", "python re module", "error"]
timestamp: 2026-12-14T18:54:27.061437+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 5
confidence: 1
---
# Summary

An attempt to scan a git diff for sensitive credentials using a complex regex failed because the case-insensitive flag `(?i)` was not placed at the start of the pattern. This prevented the security audit from completing.

## Facts
- The command attempted to use `git show` piped into a Python script to scan for secrets/tokens.
- The Python script failed with `re.PatternError: global flags not at the start of the expression`.
- The error occurred at position 183 of the regex pattern due to the placement of the `(?i)` inline flag.
- The environment is running Python 3.14.9 on macOS (darwin-arm64).

## Concepts
- regex PatternError
- inline flags
- credential scanning
- python re module

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
