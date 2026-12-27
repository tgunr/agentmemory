---
type: Error
title: Hermes export failed: Permission denied creating /home/davec/data/okf/hermes
description: Terminal command run on 2026-12-19 with exit code 1
resource: agentmemory://observation/obs_mxu6nfp6_08dcb74b92d1
tags: ["PermissionError", "shell script path migration", "Hermes conversation export", "os.makedirs", "Linux file permissions", "error"]
timestamp: 2026-12-19T08:56:23.610357+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A shell command was executed to migrate a Hermes mirror script from a macOS-style path to a $HOME-based path and then run the export. The sed replacement succeeded, but the Python exporter crashed with a PermissionError while trying to create /home/davec/data/okf/hermes, leaving no output bundle and exit code 1. The failure indicates the target directory is missing or not writable by the current user.

## Facts
- Command ran sed to replace hardcoded macOS path /Users/davec/.hermes/scripts/hermes_conversation_export.py with $HOME/.hermes/scripts/hermes_conversation_export.py in hermes-okf-mirror.sh
- grep confirmed SCRIPT, OUT, and LOG_DIR variables now point to $HOME-based paths on lines 8-10
- Python export failed at os.makedirs(out_dir, exist_ok=True) with PermissionError: [Errno 13] Permission denied: '/home/davec/data/okf/hermes'
- Command exited with rc=1; /home/davec/data/okf/hermes/bundle does not exist; du cannot access the parent directory
- Tool hint advises checking ownership/mode of target path and preferring a user-writable location; do not escalate to sudo unless genuinely required

## Concepts
- PermissionError
- shell script path migration
- Hermes conversation export
- os.makedirs
- Linux file permissions

## Files
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/hermes_conversation_export.py`
- `/home/davec/data/okf/hermes`

_Importance: 5 · Confidence: 1_
