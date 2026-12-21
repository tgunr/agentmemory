---
type: FileRead
title: Read code_health/config.py rule configuration
description: Configuration for code health ratchet: targets, exclusions, and rules table
resource: agentmemory://observation/obs_mvwclpn6_fe46693ff2d4
tags: ["code health configuration", "rule enforcement (blocking/advisory/off)", "cyclomatic complexity target", "Python static analysis / ruff", "fileread"]
timestamp: 2026-10-31T11:59:08.552537+00:00
source: agentmemory
session_id: local-afb6403797bc02f9ec96f2658cc21ca41d2ed03d9c675693830e4d14e0ef3844
importance: 3
confidence: 1
---
# Summary

Read the code health configuration file that serves as the single source of truth for rule IDs, scopes, targets, and fix text. The file defines enforcement level, per-unit metric caps, path exclusions, and a tuple of Rule dataclasses. This matters because it governs what the CI ratchet blocks on and how agents remediate findings.

## Facts
- Path: /Users/davec/.hermes/hermes-agent/scripts/code_health/config.py
- ENFORCEMENT = "blocking" master switch honoured in CI, scripts/check, and git hooks
- TARGETS: CC=20, FUNC_LINES=300, NESTING=6, FILE_LINES=2000
- METRIC_FIX maps each metric to repo-specific remediation advice text
- Exclusion tuples defined: PY_EXCLUDE, TS_EXCLUDE, TESTS, SINGLE_PROFILE
- Rule dataclass fields: id, title, fix, source (ruff|ast|regex), exclude, blocking, include, pattern_id
- WARN_UNTIL_REPLAYED = False controls heuristic rule promotion to blocking
- First rule S110 targets swallowed exceptions (try/except/pass) via ruff
- File content truncated at line 70 of the read output

## Concepts
- code health configuration
- rule enforcement (blocking/advisory/off)
- cyclomatic complexity target
- Python static analysis / ruff

## Files
- `/Users/davec/.hermes/hermes-agent/scripts/code_health/config.py`

_Importance: 3 · Confidence: 1_
