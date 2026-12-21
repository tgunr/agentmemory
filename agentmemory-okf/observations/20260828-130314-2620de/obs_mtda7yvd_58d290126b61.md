---
type: FileRead
title: base.py: per-session env vars must not persist in shared bash snapshot
description: Read base.py lines 560-581 documenting cross-session HERMES_SESSION_ID leak prevention
resource: agentmemory://observation/obs_mtda7yvd_58d290126b61
tags: ["cross-session environment leakage", "shared bash session snapshot", "per-session variable injection", "Hermes agent environment tooling", "fileread"]
timestamp: 2026-08-28T18:25:26.086922+00:00
source: agentmemory
session_id: 20260828_130314_2620de
importance: 6
confidence: 1
---
# Summary

Reading base.py revealed a documented guardrail: per-session Hermes variables must be excluded from the shared bash session snapshot to prevent one session's HERMES_SESSION_ID leaking into another. This matters because the terminal backend is shared across concurrent sessions, so leaking a foreign session identity would corrupt subsequent commands' environment.

## Facts
- File /Users/davec/.hermes/hermes-agent/tools/environments/base.py is 1550 lines total, 69891 bytes; this read covered lines 560-581 (offset 560, limit 22, truncated).
- Function _cwd_marker(session_id) returns the string f"__HERMES_CWD_{session_id}__".
- Per-session variables are bridged onto every command's process environment via tools/environments/local._inject_session_context_env, which reads gateway.session_context._VAR_MAP.
- Those variables must NEVER be persisted into the shared bash session snapshot because one long-lived backend serves many concurrent sessions (messaging gateway, TUI, desktop/web dashboard collapse the terminal to one "default" environment).
- Exporting the FIRST session's HERMES_SESSION_ID into the snapshot makes every LATER session source that stale value and see a FOREIGN session's identity, overriding the correct per-command Popen env (issue: cross-session HERMES_SESSION_ID leak via the shared snapshot).
- Stripping them from the snapshot is safe because they are re-injected on every command; a snapshot should only carry the user's own shell state (PATH, functions, exports they set), not Hermes' per-turn session identity.
- The prefix list is kept in sync with gateway.session_context._VAR_MAP: every bridged name starts with one of these prefixes, or is HERMES_UI_SESSION_ID; used by unit tests.

## Concepts
- cross-session environment leakage
- shared bash session snapshot
- per-session variable injection
- Hermes agent environment tooling

## Files
- `/Users/davec/.hermes/hermes-agent/tools/environments/base.py`

_Importance: 6 · Confidence: 1_
