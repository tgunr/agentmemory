---
type: FileRead
title: Read session-transfer quick command integration notes
description: Lines 30-54 of quick-command-integration.md
resource: agentmemory://observation/obs_muuquxic_2ec496dc96a1
tags: ["Hermes quick commands", "shell argument expansion", "session transfer", "fileread"]
timestamp: 2026-10-05T04:22:58.592895+00:00
source: agentmemory
session_id: 20261002_015329_60e768
importance: 3
confidence: 1
---
# Summary

This section documents how the transfer session quick command should be wired into Hermes and how its script arguments are passed. It clarifies dispatcher argument expansion limitations and the optional source profile behavior.

## Facts
- The Hermes quick-command dispatcher only expands `$1` and `$@`; `$2`, `$3`, and later placeholders are passed through literally.
- The example quick command invokes `python3 ~/.hermes/skills/rare/session-transfer/scripts/transfer_session.py "$@"` with type `exec`.
- If only one combined argument string is needed, use `"$1"`.
- The bundled script expects `python3 .../transfer_session.py <session_id_or_this> <target_profile> [project_name] [source_profile]`.
- `source_profile` is optional and only needed when transferring a non-`this` session from a non-active profile, or when using `this` from a different profile.

## Concepts
- Hermes quick commands
- shell argument expansion
- session transfer

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/references/quick-command-integration.md`

_Importance: 3 · Confidence: 1_
