---
type: CommandRun
title: Hermes nondeterminism verification run (launchd)
description: Tested yaml import across 3 venv/path scenarios, 10 runs each
resource: agentmemory://observation/obs_muuut4lc_cdb679e0a856
tags: ["Python venv", "sys.path", "ModuleNotFoundError", "determinism diagnosis", "commandrun"]
timestamp: 2026-10-05T06:13:32.923738+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A launchd-bootstrapped verification script ran 30 total Python invocations across three venv/sys.path configurations to check for nondeterministic yaml import failures. Every run deterministically failed with ModuleNotFoundError for yaml, using the same interpreter and sys.path, ruling out environment nondeterminism as the cause.

## Facts
- Three scenarios tested: nopp-venv, pp-agentvenv, pp-venv, each n=10 runs
- All 30 runs show yaml=ModuleNotFoundError with identical sys.path hash 0bf14457e8
- All runs use python executable /Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/bin/python3
- Verdict: DETERMINISTIC within a run (no nondeterminism observed)
- Result written to /tmp/hermes-nondet-result.json

## Concepts
- Python venv
- sys.path
- ModuleNotFoundError
- determinism diagnosis

## Files
- `/tmp/hermes-nondet-result.json`
- `/tmp/local.hermes.verify.nondet.plist`

_Importance: 5 · Confidence: 1_
