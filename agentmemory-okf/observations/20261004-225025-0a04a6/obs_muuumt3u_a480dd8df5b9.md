---
type: file_write
title: Confirming experiment probe written to /tmp/hermes-confirm-probe.py
description: Controlled test isolating whether stale editable-install finder breaks `import yaml`
resource: agentmemory://observation/obs_muuumt3u_a480dd8df5b9
tags: ["editable install finder", "sys.meta_path", "import yaml failure", "causal experiment", "file_write"]
timestamp: 2026-10-05T06:08:38.104216+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A controlled A/B probe was created to causally test whether a stale editable-install finder is responsible for `import yaml` failures. The treatment neutralizes editable finders from sys.meta_path while keeping PYTHONPATH pointed at the agent dir; if C/D pass where A/B/E fail, the finder is confirmed as the cause.

## Facts
- File written: /tmp/hermes-confirm-probe.py (3640 bytes), lint ok
- Gate under test: `import yaml\nfrom run_agent import AIAgent\n`
- AGENT_DIR = /Users/davec/.hermes/hermes-agent; PYTHONPATH set to AGENT_DIR in PP_ENV
- Plain gate file: /tmp/hermes-gate-plain.py; neutralized gate: /tmp/hermes-gate-neutral.py strips editable finders from sys.meta_path and sys.path hook entries
- Interpreters tested: /Users/davec/.venv/bin/python3 and /Users/davec/.hermes/hermes-agent/venv/bin/python3
- Six runs: A (control -c form, venv), B (control file, venv), C (treatment neutralized, venv), D (treatment neutralized, agent venv), E (control file, agent venv), F (venv no PYTHONPATH)
- Results persisted to /tmp/hermes-confirm-result.json (or PROBE_OUT env override)

## Concepts
- editable install finder
- sys.meta_path
- import yaml failure
- causal experiment

## Files
- `/tmp/hermes-confirm-probe.py`

_Importance: 5 · Confidence: 1_
