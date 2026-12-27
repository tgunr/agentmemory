---
type: CommandRun
title: Git history search for type: slash in hermes config
description: Searched ~/.hermes for profiles/develop/config.yaml history
resource: agentmemory://observation/obs_mt4ijh8u_eb5c788b6a9b
tags: ["git log", "git pickaxe -S", "hermes config", "profiles/develop/config.yaml", "commandrun"]
timestamp: 2026-08-22T15:08:24.457491+00:00
source: agentmemory
session_id: 20260822_095657_6e74af
importance: 3
confidence: 1
---
# Summary

The user investigated the git history of ~/.hermes to determine when type: slash was introduced in profiles/develop/config.yaml. Both the recent commit log for that path and the pickaxe search for the string returned no results, indicating the file or configuration key does not exist in the repository's visible history.

## Facts
- Ran git log --oneline -3 -- profiles/develop/config.yaml in ~/.hermes
- Ran git log -S 'type: slash' --oneline -- profiles/develop/config.yaml config.yaml | head -5
- Exit code was 0
- Only output was the echo header === when was type: slash introduced? ===; both git commands returned empty results
- No commits found touching profiles/develop/config.yaml and no history matches for the string type: slash

## Concepts
- git log
- git pickaxe -S
- hermes config
- profiles/develop/config.yaml

## Files
- `~/.hermes/profiles/develop/config.yaml`

_Importance: 3 · Confidence: 1_
