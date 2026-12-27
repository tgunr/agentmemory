---
type: FileRead
title: Quick Command Integration reference read
description: /Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md
resource: agentmemory://observation/obs_mtcmna4n_30709a4855a6
tags: ["slash command integration", "Hermes quick commands", "session transfer", "shell argument forwarding $@", "fileread"]
timestamp: 2026-08-28T07:25:29.732494+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 2
confidence: 1
---
# Summary

Read the quick-command integration reference documenting the /session-transfer slash command, its argument forwarding requirements, YAML quick command config, script invocation signature, and post-transfer verification SQL. This establishes how session transfer commands are wired into Hermes and what positional argument forwarding behavior the dispatcher supports.

## Facts
- Supported slash syntax: /session-transfer <session_id_or_this> <target_profile> [project_name]
- `this` refers to current active session in the active/source profile
- Quick command config must use `"$@"` to forward all args as separate positional parameters
- Hermes quick-command dispatcher only expands `$1` and `$@`; `$2`, `$3`, etc. are passed through literally
- YAML config maps session-transfer to: python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py "$@"
- Bundled script expects: <session_id_or_this> <target_profile> [project_name] [source_profile]
- source_profile is optional, only needed when transferring a non-`this` session from a non-active profile
- Verification queries target profile's ~/.hermes/profiles/<target>/state.db for sessions and messages tables

## Concepts
- slash command integration
- Hermes quick commands
- session transfer
- shell argument forwarding $@

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 2 · Confidence: 1_
