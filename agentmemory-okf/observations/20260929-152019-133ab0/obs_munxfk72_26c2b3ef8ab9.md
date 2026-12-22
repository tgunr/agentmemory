---
type: CommandRun
title: Compared _resolve_hermes_bin between origin/main and main~1
description: gateway/run.py in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munxfk72_26c2b3ef8ab9
tags: ["hermes binary resolution", "PATH shadowing attack", "importlib.util.find_spec", "gateway/run.py", "commandrun"]
timestamp: 2026-09-30T09:52:35.580065+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

Verified that the _resolve_hermes_bin function in gateway/run.py is identical between origin/main and main~1. The function resolves the hermes CLI binary for update/restart by preferring the running interpreter's python -m hermes_cli.main module argv over a PATH lookup, mitigating a shadowing attack (CVE reference #111569) where an attacker-planted hermes binary could be re-executed. No code change was detected between the two revisions.

## Facts
- Command used git show to extract _resolve_hermes_bin body from origin/main and main~1 (pre-patch)
- Both versions are identical: prefers sys.executable -m hermes_cli.main, falls back to shutil.which("hermes"), else None
- Docstring cites security issue #111569: PATH-first lookup lets attacker-planted hermes shadow the running install during /update or /restart re-exec
- Function returns Optional[list[str]] and is followed by _PROFILE_ID_KEY_RE regex definition in both versions
- Exit code 0, no errors

## Concepts
- hermes binary resolution
- PATH shadowing attack
- importlib.util.find_spec
- gateway/run.py

## Files
- `gateway/run.py`

_Importance: 5 · Confidence: 1_
