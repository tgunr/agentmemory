---
type: file_write
title: Wrote launchd ground-truth interpreter probe script
description: Diagnostic probe for Hermes agent bootstrap gate, written to /tmp
resource: agentmemory://observation/obs_muuqa3a7_921127f0ee04
tags: ["launchd", "Python interpreter probe", "sys.executable", "bootstrap gate", "hermes agent", "file_write"]
timestamp: 2026-10-05T04:06:46.300176+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A ground-truth Python interpreter probe was written to /tmp to diagnose Hermes agent bootstrap failures. Because the agent's shell rewrites python3 invocations and swaps sys.executable, the probe must be spawned directly by launchd to be trustworthy. It gathers interpreter state, tests key module imports, and invokes hermes-verify-combo.py with PYTHONPATH configured as the bootstrap sets it.

## Facts
- Wrote /tmp/hermes-verify-launchd-probe.py (resolved to /private/tmp/hermes-verify-launchd-probe.py), 1985 bytes
- Probe collects sys.version, sys.executable, sys.prefix, sys.path, argv0, cwd, and PYTHONPATH/PYTHONHOME/HERMES_WEBUI_PYTHON env vars
- Tests individual imports of yaml, cryptography, run_agent, and hermes_cli, recording OK or error type/message
- Runs hermes-verify-combo.py via subprocess with PYTHONPATH set to /Users/davec/.hermes/hermes-agent, capturing returncode/stdout/stderr
- Writes JSON result to PROBE_OUT env var or /tmp/hermes-probe-result.json
- Must be run by launchd, not the agent's shell, because the shell rewrites python3 invocations (injects runpy/exec, swaps sys.executable)

## Concepts
- launchd
- Python interpreter probe
- sys.executable
- bootstrap gate
- hermes agent

## Files
- `/private/tmp/hermes-verify-launchd-probe.py`

_Importance: 5 · Confidence: 1_
