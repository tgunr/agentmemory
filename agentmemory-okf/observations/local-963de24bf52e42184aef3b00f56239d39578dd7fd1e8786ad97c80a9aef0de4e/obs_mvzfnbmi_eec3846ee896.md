---
type: CommandRun
title: Unfinished Hermes session audit completed
description: Ran unfinished_session_audit.py via python3.11; exit code 0
resource: agentmemory://observation/obs_mvzfnbmi_eec3846ee896
tags: ["unfinished session audit", "Hermes session tracking", "osascript Reminders integration", "unfinished_session_audit.py", "commandrun"]
timestamp: 2026-11-02T15:47:41.078821+00:00
source: agentmemory
session_id: local-963de24bf52e42184aef3b00f56239d39578dd7fd1e8786ad97c80a9aef0de4e
importance: 5
confidence: 1
---
# Summary

An unfinished-session audit script was executed and reported 9 stale Hermes sessions spanning October 10-30, 2026. The oldest pending task is setting up the project workspace; many sessions involve writing git commit messages. The system Reminders integration could not create a reminder because Hermes lacks Reminders permissions under Privacy & Security settings.

## Facts
- Script executed: /Users/davec/.hermes/scripts/unfinished_session_audit.py
- Interpreter: /Users/davec/.local/share/uv/python/cpython-3.11.11-macos-aarch64-none/bin/python3.11
- Exit code: 0; audit found 9 unfinished sessions
- Session dates range from 2026-10-10 to 2026-10-30
- Oldest session: 20261010_091114_24f91a "Setup project workspace [default]" with last message about "/project" skill failing
- osascript/Reminders integration failed (rc=1) due to missing Reminders permissions in System Settings
- Reminder creation was skipped; scan results remain valid

## Concepts
- unfinished session audit
- Hermes session tracking
- osascript Reminders integration
- unfinished_session_audit.py

## Files
- `/Users/davec/.hermes/scripts/unfinished_session_audit.py`

_Importance: 5 · Confidence: 1_
