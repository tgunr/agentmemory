---
type: CommandRun
title: Search for "uplauncher" in configs and pip index
description: Investigation to identify whether uplauncher is a real installed or packaged tool
resource: agentmemory://observation/obs_mt9xbfj7_afffcb518290
tags: ["package installation verification", "pip show / pip index versions", "config file grep (YAML/TOML/CFG)", "dependency discovery", "commandrun"]
timestamp: 2026-08-26T10:00:54.111039+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 2
confidence: 1
---
# Summary

The agent tried to determine what "uplauncher" is by scanning Hermes config/build files for references and checking whether it is installed or available on PyPI. All checks came back empty or failed, indicating uplauncher is not a known local dependency and its identity remains unverified. This negative result matters before relying on it in any setup or install step.

## Facts
- Recursive grep for "uplauncher" in *.yaml, *.toml, *.cfg, Makefile, *.sh under /Users/davec/.hermes/ returned no matches (first 20 lines empty).
- Grep of pyproject.toml, setup.py, setup.cfg in /Users/davec/.hermes/hermes-agent/ for "uplauncher" returned no output.
- `pip show uplauncher` reports "not installed via pip".
- `pip index versions uplauncher` failed (likely no network/registry access or no such package), so existence as a PyPI package is unconfirmed.
- Command exited with code 0 due to the chained fallback echos; overall result is negative evidence only.

## Concepts
- package installation verification
- pip show / pip index versions
- config file grep (YAML/TOML/CFG)
- dependency discovery

## Files
- `/Users/davec/.hermes/hermes-agent/pyproject.toml`
- `/Users/davec/.hermes/hermes-agent/setup.py`
- `/Users/davec/.hermes/hermes-agent/setup.cfg`

_Importance: 2 · Confidence: 1_
