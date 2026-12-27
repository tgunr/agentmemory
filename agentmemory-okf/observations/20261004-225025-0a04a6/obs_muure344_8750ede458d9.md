---
type: CommandRun
title: Verified PyYAML/cryptography across venvs and cleaned launchd jobs
description: Post-tool hook after terminal inspection of package availability and watchdog job state
resource: agentmemory://observation/obs_muure344_8750ede458d9
tags: ["Python venv site-packages inspection", "PyYAML / cryptography dependency verification", "launchd job cleanup and watchdog monitoring", "security scan auto-approval", "commandrun"]
timestamp: 2026-10-05T04:37:52.321647+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

Ran a shell loop to confirm PyYAML and cryptography are installed across candidate Python virtual environments, finding both present in the py3.13 and two py3.11 venvs but missing from the python3.14 toolchain. Then removed temporary verification launchd plists and booted out two verify jobs, leaving the real ai.hermes.webui-watchdog job untouched and still in a failing state (exit 0). The command triggered a HIGH security scan flag for nested executable bodies but was auto-approved.

## Facts
- PyYAML (yaml/__init__.py) present in 3 site-packages: /Users/davec/.venv/lib/python3.13/site-packages, /Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages, /Users/davec/hermes-webui/.venv/lib/python3.11/site-packages
- cryptography present in same 3 venvs; versions: 48.0.1 (py3.13 .venv), 50.0.0 (hermes-agent py3.11), 49.0.0 (hermes-webui py3.11)
- cryptography absent from /Users/davec/.hermes/tools/python-3.14.7*/lib/python3.14/site-packages
- Cleanup removed /tmp/local.hermes.verify.*.plist; launchctl bootout succeeded for local.hermes.verify.boot and local.hermes.verify.why; probe was not loaded
- Real webui job ai.hermes.webui-watchdog still present with exit code 0 (still failing/not running); ai.hermes.webui also listed
- Command was flagged by security scan (HIGH nested executable body, destructive command risk) but auto-approved by smart approval; exit_code 0

## Concepts
- Python venv site-packages inspection
- PyYAML / cryptography dependency verification
- launchd job cleanup and watchdog monitoring
- security scan auto-approval

## Files
- `/Users/davec/.venv/lib/python3.13/site-packages`
- `/Users/davec/.hermes/hermes-agent/venv/lib/python3.11/site-packages`
- `/Users/davec/hermes-webui/.venv/lib/python3.11/site-packages`
- `/Users/davec/.hermes/tools/python-3.14.7+202****0901-darwin-arm64/lib/python3.14/site-packages`
- `/tmp/local.hermes.verify.*.plist`

_Importance: 5 · Confidence: 1_
