---
type: CommandRun
title: Hermes WebUI bootstrap logs show Python venv dependency conflict
description: Tailed all /tmp/hermes-boot-*.log files; every log reports the same environment error
resource: agentmemory://observation/obs_muuqf33g_a871ef5638bb
tags: ["Python virtual environment", "WebUI dependency conflict", "HERMES_WEBUI_PYTHON environment variable", "Hermes Agent bootstrap", "commandrun"]
timestamp: 2026-10-05T04:10:39.337583+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 5
confidence: 1
---
# Summary

The agent tailed all Hermes bootstrap log files in /tmp to diagnose a WebUI setup failure. Every log reports an identical Python environment conflict: the environment cannot simultaneously import WebUI dependencies and the Hermes Agent. The logs advise setting HERMES_WEBUI_PYTHON to the Hermes Agent venv Python or installing WebUI requirements into that environment, indicating a virtualenv isolation issue during bootstrap.

## Facts
- Five log files were inspected: hermes-boot-agent-venv-3.11.log, hermes-boot-plist-venv-3.13.log, hermes-boot-pyenv-3.12-base.log, hermes-boot-pyenv-3.13-base.log, hermes-boot-webui-local-venv.log
- Each log ends with: "[bootstrap] ERROR: Python environment cannot import both WebUI dependencies and Hermes Agent."
- Suggested fix from logs: set HERMES_WEBUI_PYTHON to the Hermes Agent venv Python, or install WebUI requirements into that environment
- Command exit code was 0; no shell error, only application-level ERROR in logs

## Concepts
- Python virtual environment
- WebUI dependency conflict
- HERMES_WEBUI_PYTHON environment variable
- Hermes Agent bootstrap

## Files
- `/tmp/hermes-boot-agent-venv-3.11.log`
- `/tmp/hermes-boot-plist-venv-3.13.log`
- `/tmp/hermes-boot-pyenv-3.12-base.log`
- `/tmp/hermes-boot-pyenv-3.13-base.log`
- `/tmp/hermes-boot-webui-local-venv.log`

_Importance: 5 · Confidence: 1_
