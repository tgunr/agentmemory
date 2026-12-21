---
type: CommandRun
title: Inspect ~/.hermes directory and per-profile state.db files
description: Located main state.db plus 9 profile-scoped state.db files
resource: agentmemory://observation/obs_mtcmxbpv_5b9d8af90dc7
tags: ["state.db", "profiles", "SQLite storage", "multi-profile architecture", "~/.hermes directory layout", "commandrun"]
timestamp: 2026-08-28T07:33:18.350553+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 3
confidence: 1
---
# Summary

Ran a directory listing and shallow find to confirm the layout of the ~/.hermes store: a single large top-level state.db (~427 MB) plus separate state.db files inside nine named profile directories. This confirms a multi-profile architecture where each profile keeps its own SQLite state database alongside the shared root database.

## Facts
- Main directory /Users/davec/.hermes has mode drwx------, 132 entries, modified Aug 28 02:33
- Main state.db at /Users/davec/.hermes/state.db is 426,897,408 bytes (~427 MB), mode -rw-r--r--, modified Aug 28 02:32
- /Users/davec/.hermes/profiles is drwxr-xr-x with 11 entries, modified Aug 4 14:48
- Profile state.db files found (maxdepth 2): personal, develop, ranch, shop, default, ai, cc, ollama, systems
- Command exited 0 with no errors; stderr suppressed via 2>/dev/null

## Concepts
- state.db
- profiles
- SQLite storage
- multi-profile architecture
- ~/.hermes directory layout

## Files
- `/Users/davec/.hermes/state.db`
- `/Users/davec/.hermes/profiles`
- `/Users/davec/.hermes/profiles/personal/state.db`
- `/Users/davec/.hermes/profiles/develop/state.db`
- `/Users/davec/.hermes/profiles/ranch/state.db`
- `/Users/davec/.hermes/profiles/shop/state.db`
- `/Users/davec/.hermes/profiles/default/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/ollama/state.db`
- `/Users/davec/.hermes/profiles/systems/state.db`

_Importance: 3 · Confidence: 1_
