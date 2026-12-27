---
type: FileRead
title: Read cron scheduler script subprocess execution logic
description: Lines 330-389 of scheduler_script.py
resource: agentmemory://observation/obs_mtoipft7_e40fe89f7fe2
tags: ["cron script execution", "subprocess timeout", "process tree kill", "environment overlay", "fileread"]
timestamp: 2026-09-05T15:08:26.033275+00:00
source: agentmemory
session_id: cron_90fe00e4e84b_20260905_100353
importance: 3
confidence: 1
---
# Summary

This section implements cron script execution with cancellation and timeout handling. It launches the script in a separate session, monitors the deadline, performs tree-killing cleanup on cancel or timeout, then captures and redacts output.

## Facts
- Resolves script path, obtains script timeout, prepares argv and env overlay, then launches subprocess.
- Uses start_new_session=True on non-Windows; Windows uses creation flags with UTF-8 replace decoding.
- Environment comes from build_subprocess_env() updated with env_overlay.
- Subprocess cwd is workdir when configured, otherwise the script parent directory.
- Execution loop checks cancel_event and deadline; cancel/timeout trigger _terminate_cron_script_tree and _drain_script_pipes.
- Timeout returns "Script timed out after {script_timeout}s: {path}".
- Captured stdout and stderr are stripped, with secrets redacted before return paths.

## Concepts
- cron script execution
- subprocess timeout
- process tree kill
- environment overlay

## Files
- `/Users/davec/.hermes/hermes-agent/cron/scheduler_script.py`

_Importance: 3 · Confidence: 1_
