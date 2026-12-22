---
type: file_write
title: Diagnostic probe written to investigate yaml import failure with PYTHONPATH
description: Wrote /tmp/hermes-why-probe.py to capture sys.path and import results across env variants
resource: agentmemory://observation/obs_muuqg3tc_fcf6f96fdff6
tags: ["PYTHONPATH", "sys.path", "import shadowing", "Python environment diagnostics", "file_write"]
timestamp: 2026-10-05T04:11:26.926076+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A diagnostic Python probe was written to /tmp/hermes-why-probe.py to reproduce and diagnose why `import yaml` fails only when PYTHONPATH includes the agent directory (/Users/davec/.hermes/hermes-agent). The probe spawns /Users/davec/.venv/bin/python3 across three PYTHONPATH variants and two working directories, capturing sys.path, site-packages, and import results for yaml and run_agent, then writes results to /tmp/hermes-why-result.json.

## Facts
- Wrote 2652 bytes to /tmp/hermes-why-probe.py (resolved to /private/tmp/hermes-why-probe.py); verified true, lint ok
- Probe uses interpreter /Users/davec/.venv/bin/python3 with three PYTHONPATH variants: none, agent dir /Users/davec/.hermes/hermes-agent, and /tmp
- Each variant runs at two cwds (/tmp and /Users/davec/hermes-webui), capturing sys.version, sys.executable, sys.prefix, cwd, PYTHONPATH env, sys.path, site-packages, yaml import result, and run_agent import result
- Results written to PROBE_OUT env var or /tmp/hermes-why-result.json as JSON

## Concepts
- PYTHONPATH
- sys.path
- import shadowing
- Python environment diagnostics

## Files
- `/tmp/hermes-why-probe.py`

_Importance: 5 · Confidence: 1_
