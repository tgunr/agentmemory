---
type: CommandRun
title: Hermes gate verification failed: yaml module missing in all three venvs
description: Post-tool hook running cleanup + launchctl bootstrap + log inspection
resource: agentmemory://observation/obs_muurn7ul_c446f42f4da0
tags: ["Python venv", "PyYAML missing module", "launchctl bootstrap", "shell pipeline exit code masking", "commandrun"]
timestamp: 2026-10-05T04:44:58.359809+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

A verification command cleaned temp files, launched a Hermes gate plist, and inspected logs. All three target Python virtual environments failed to import the yaml module needed by run_agent.py, so the gate check did not succeed. The zero exit code is misleading because it reflects the last pipe segment, and the security tooling flagged the command as high/critical risk before user approval.

## Facts
- Command removed /tmp/hermes-gate-exact-result.json, .out.log, .err.log then bootstrapped /tmp/local.hermes.verify.gate.plist via launchctl
- Three Python environments tested: [venv313] /Users/davec/.venv/bin/python3, [agentvenv311] /Users/davec/.hermes/hermes-agent/venv/bin/python3, [webuivenv311] /Users/davec/hermes-webui/.venv/bin/python3
- All three failed with ModuleNotFoundError: No module named 'yaml' when importing run_agent.AIAgent
- Result file written: /tmp/hermes-gate-exact-result.json
- reported exit_code 0 is from the final pipeline (head/cat), not the failing verification; run must be treated as FAILED
- Command was blocked by security scan (nested executable body unresolved, mass deletion in root path, destructive burst) and approved by the user

## Concepts
- Python venv
- PyYAML missing module
- launchctl bootstrap
- shell pipeline exit code masking

## Files
- `/tmp/hermes-gate-exact-result.json`
- `/tmp/hermes-gate-exact.out.log`
- `/tmp/hermes-gate-exact.err.log`
- `/tmp/local.hermes.verify.gate.plist`
- `/Users/davec/.hermes/hermes-agent/run_agent.py`

_Importance: 5 · Confidence: 1_
