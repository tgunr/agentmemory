---
type: file_write
title: Nondeterminism probe script for yaml import failures
description: Writes /tmp/hermes-nondet-probe.py to test whether yaml import failures are non-deterministic
resource: agentmemory://observation/obs_muuuriiv_22bbd8f925df
tags: ["Python import nondeterminism", "sys.path shadowing", "environment variable isolation", "yaml module import failure", "file_write"]
timestamp: 2026-10-05T06:12:17.661225+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 6
confidence: 1
---
# Summary

A probe script was written to determine whether yaml import failures are non-deterministic or caused by harness/environment interaction. It controls time-drift by interleaving env variants (PYTHONPATH set vs unset) within a single run, with each child reporting its own interpreter, sys.path hash, environment, and import results. This isolates whether identical argv produces differing results within one run.

## Facts
- File written: /private/tmp/hermes-nondet-probe.py (4766 bytes, lint ok)
- Script launches a single parent (no shell) that runs the same child 10 times across 3 env/interpreter combos
- Child script (/tmp/hermes-nd-child.py) reports: python version, executable, prefix, sys.path hash, cwd, env vars, flags, meta_path, yaml import result, run_agent AIAgent import result
- Three tags tested: pp-venv (PYTHONPATH set, venv python), nopp-venv (no PYTHONPATH, venv python), pp-agentvenv (PYTHONPATH set, agent venv python)
- Shadowing check scans /tmp for yaml, sitecustomize, usercustomize, run_agent files/dirs
- Base env uses PATH with /Users/davec/.venv/bin first; PYTHONPATH variant adds /Users/davec/.hermes/hermes-agent
- Child runs with cwd=/tmp, timeout 120s per invocation

## Concepts
- Python import nondeterminism
- sys.path shadowing
- environment variable isolation
- yaml module import failure

## Files
- `/private/tmp/hermes-nondet-probe.py`
- `/tmp/hermes-nd-child.py`

_Importance: 6 · Confidence: 1_
