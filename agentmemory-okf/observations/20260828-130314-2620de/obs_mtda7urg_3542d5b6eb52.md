---
type: CommandRun
title: Inspect HERMES cwd marker implementation in terminal environments
description: Searched tools/environments/base.py and gateway/run.py to trace how the terminal tool scopes per-session working directories
resource: agentmemory://observation/obs_mtda7urg_3542d5b6eb52
tags: ["cwd marker", "terminal tool session environment", "subprocess environment injection", "working directory tracking", "commandrun"]
timestamp: 2026-08-28T18:25:20.761688+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 6
confidence: 1
---
# Summary

The investigation traced how the terminal backend tags command output with a per-session cwd marker so the shell session's working directory can be tracked. The marker is generated in tools/environments/base.py from the session id and embedded in shell printf commands, then parsed from stdout. The follow-up check of gateway/run.py produced no output, indicating the session id is not injected into subprocess environments there.

## Facts
- tools/environments/base.py:562 defines _cwd_marker(session_id: str) returning f"__HERMES_CWD_{session_id}__"
- tools/environments/base.py:694 assigns self._cwd_marker = _cwd_marker(self._session_id), so each environment instance has a session-scoped marker
- base.py:838 and base.py:1028 build printf snippets that print the marker plus $(pwd -P) between marker delimiters to record the working directory
- base.py:1411 docstring documents parsing the __HERMES_CWD_{session}__ marker from stdout; line 1424 sets marker = self._cwd_marker
- rg over tools/environments/*.py found no other _cwd_marker assignments or __HERMES_CWD_ usages beyond base.py
- The gateway/run.py build_subprocess_env check (lines 18427-18460) returned no matches for SESSION_ID or HERMES_ env injection, suggesting HERMES_SESSION_ID is not passed via subprocess env

## Concepts
- cwd marker
- terminal tool session environment
- subprocess environment injection
- working directory tracking

## Files
- `tools/environments/base.py`
- `tools/environments/local.py`
- `gateway/run.py`

_Importance: 6 · Confidence: 1_
