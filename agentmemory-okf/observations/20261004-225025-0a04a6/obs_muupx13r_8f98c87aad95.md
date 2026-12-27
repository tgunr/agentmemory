---
type: file_write
title: Wrote Hermes Python interpreter matrix verification script
description: Created /tmp/hermes-verify-matrix.py to test multiple venvs against two verification scripts
resource: agentmemory://observation/obs_muupx13r_8f98c87aad95
tags: ["Python subprocess matrix testing", "venv verification", "PYTHONPATH environment validation", "file_write"]
timestamp: 2026-10-05T03:56:36.948291+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 4
confidence: 1
---
# Summary

A matrix verification script was written to validate which Python interpreters can successfully run Hermes verification scripts. It iterates through candidate virtual environments and the HERMES_PYTHON runtime, executing both a combined yaml+agent check and an agent-only check with PYTHONPATH pointing to the Hermes agent directory, then prints return codes and stderr for each combination. This is environment debugging tooling for confirming Python execution paths across Hermes components.

## Facts
- Wrote 905 bytes to /tmp/hermes-verify-matrix.py (resolved: /private/tmp/hermes-verify-matrix.py)
- Script tests 4 Python candidates: plist venv, agent venv (0.21.5), webui .venv, and HERMES_PYTHON env var runtime
- For each candidate, runs /tmp/hermes-verify-combo.py (yaml+agent) and /tmp/hermes-verify-agentonly.py (agent-only)
- AGENT_DIR set to /Users/davec/.hermes/hermes-agent; PYTHONPATH exported to subprocess env
- Lint status ok, write verified true, dirs created true

## Concepts
- Python subprocess matrix testing
- venv verification
- PYTHONPATH environment validation

## Files
- `/tmp/hermes-verify-matrix.py`

_Importance: 4 · Confidence: 1_
