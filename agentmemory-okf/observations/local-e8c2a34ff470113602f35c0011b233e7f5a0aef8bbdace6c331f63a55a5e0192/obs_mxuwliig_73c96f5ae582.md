---
type: CommandRun
title: Inspect Hermes config, processes, and systemd user units
description: Diagnostic terminal command to check Hermes agent runtime state
resource: agentmemory://observation/obs_mxuwliig_73c96f5ae582
tags: ["Hermes agent runtime", "process supervision", "process_supervisor.sh", "systemd user units", "systemd-run scope", "Hermes configuration", "credential env var passthrough", "process inspection with ps", "commandrun"]
timestamp: 2026-12-19T21:02:43.960852+00:00
source: agentmemory
session_id: local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192
importance: 3
confidence: 1
---
# Summary

A diagnostic terminal command inspected the Hermes runtime: config file metadata, running Hermes-related processes, systemd user units, and top-level config keys. It revealed a browser_harness.daemon process, a supervised python agent process, and a systemd-run foreground scope that handles credential env var pass-through (values masked). The output was truncated, so the config key listing was not fully observed; this matters for understanding how Hermes is orchestrated on this machine.

## Facts
- Config file /home/davec/.hermes/config.yaml exists, 31454 bytes, mode 0600 (-rw-------), owner davec:davec, last modified Dec 19 06:18
- Commands used: ls -la on config, ps aux grep for hermes filtered with awk, systemctl --user list-units grep hermes, and grep of top-level config keys matching pattern ^[a-z_]+:
- Process 1611401: python3 (-m browser_harness.daemon) from /home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3
- Process 2874844: python3 -I -c 'import ...' launched by Hermes; process 2877201 is /bin/sh /home/davec/.hermes/hermes-agent/hermes_cli/process_supervisor.sh 2874844
- Systemd user scope hermes-fg-2874844-8adcebf9.scope is loaded/active/running, wrapping a bash command that restores credential env vars via _HERMES_RUNTIME_PASSTHROUGH_* variables
- Mounted units: home-davec-.hermes.mount (/home/davec/.hermes) and home-davec-hermes\x2dbackups.mount (/home/davec/hermes-backups) are active
- Hook metadata: tool_call_id call_5704c63057dfa1e891773d5e, task_id local-e8c2a34ff470113602f35c0011b233e7f5a0aef8bbdace6c331f63a55a5e0192, duration 578ms, status ok, no error

## Concepts
- Hermes agent runtime
- process supervision
- process_supervisor.sh
- systemd user units
- systemd-run scope
- Hermes configuration
- credential env var passthrough
- process inspection with ps

## Files
- `/home/davec/.hermes/config.yaml`
- `/home/davec/.hermes/hermes-agent/hermes_cli/process_supervisor.sh`
- `/home/davec/.hermes/tools/python-3.14.9+20261021-linux-x64/bin/python3`
- `/home/davec/hermes-backups`

_Importance: 3 · Confidence: 1_
