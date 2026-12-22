---
type: CommandRun
title: Git commit ca9b29545 fixes gateway profile reporting from HERMES_HOME
description: Inspected commit diff for tui_gateway/server.py in ~/.hermes/hermes-agent
resource: agentmemory://observation/obs_ms68gpvc_f0608ba1bd9d
tags: ["gateway profile derivation", "HERMES_HOME resolution", "tui_gateway/server.py", "commandrun"]
timestamp: 2026-07-29T15:22:09.525478+00:00
source: agentmemory
session_id: 20260729_083331_2ab38b
importance: 6
confidence: 1
---
# Summary

The user inspected a git commit in ~/.hermes/hermes-agent that fixes profile reporting in the TUI gateway. The commit changes tui_gateway/server.py to derive the profile from the resolved HERMES_HOME rather than re-reading the sticky active_profile file, preventing a mismatch between the displayed profile and where sessions are actually persisted.

## Facts
- Commit ca9b29545dc8e45ebf0cd8bfd2057d69537eccea by Dave Carlton, dated 2026-07-29 08:39:37 -0500
- Commit message: fix(gateway): report profile derived from HERMES_HOME, not sticky active_profile
- The gateway previously re-read the sticky active_profile file at runtime, which can diverge from where sessions are persisted (_get_db() keys off HERMES_HOME)
- New function _launch_profile_name() resolves the launched profile from resolved HERMES_HOME path
- If HERMES_HOME equals platform default, profile is 'default'; if under profiles/, directory name is the profile; otherwise falls back to sticky active_profile file
- tui_gateway/server.py changed: 35 insertions, 6 deletions; added import of _get_platform_default_hermes_home from hermes_constants
- Issue referenced: #22502 class — stale active_profile causes TUI to show one profile while silently writing sessions to another

## Concepts
- gateway profile derivation
- HERMES_HOME resolution
- tui_gateway/server.py

## Files
- `tui_gateway/server.py`

_Importance: 6 · Confidence: 1_
