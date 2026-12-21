---
type: FileRead
title: Read mini-suspend.sh lines 14-25: host guard and dry-run flag
description: Partial read of Hermes suspend script on macOS host
resource: agentmemory://observation/obs_mvf2b0jq_337104cced57
tags: ["shell script host guard", "dry-run flag", "process protection allowlist", "state file persistence", "macOS suspend script", "Hermes scripts", "fileread"]
timestamp: 2026-10-19T09:38:48.317707+00:00
source: agentmemory
session_id: 20261019_043607_c23d64
importance: 3
confidence: 1
---
# Summary

Partial read of the mini-suspend.sh script revealed its safety scaffolding: a hostname guard that refuses to run on anything not matching *mini (exit code 2), a --dry-run flag, a state file under ~/.hermes, and a PROTECTED process list of Hermes, Finder, and iTerm2. These confirm the script is host-restricted and avoids killing key user applications during suspend.

## Facts
- File /Users/davec/.hermes/scripts/mini-suspend.sh has 120 lines and 5016 bytes; this read covered lines 14-25 (offset 14, limit 12), remaining content truncated
- STATE_FILE is set to "$HOME/.hermes/mini-suspend-state.txt"
- DRY_RUN defaults to 0 and is set to 1 when first argument equals --dry-run
- HOST is set from hostname; a case guard requires HOST to match *mini*, otherwise prints an ERROR to stderr saying mini-suspend only runs on mini.local and exits with code 2
- PROTECTED is a regex variable set to "Hermes|Finder|iTerm2" (likely processes excluded from suspension)

## Concepts
- shell script host guard
- dry-run flag
- process protection allowlist
- state file persistence
- macOS suspend script
- Hermes scripts

## Files
- `/Users/davec/.hermes/scripts/mini-suspend.sh`

_Importance: 3 · Confidence: 1_
