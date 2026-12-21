---
type: Search
title: SKILLS_DIR and external skills directory resolution in Hermes agent
description: grep over skills_tool.py and agent/skill_utils.py
resource: agentmemory://observation/obs_mtaidlrh_b939b3ec3d81
tags: ["SKILLS_DIR", "HERMES_HOME", "get_external_skills_dirs", "profile-scoped skills directory resolution", "search"]
timestamp: 2026-08-26T19:50:27.434610+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 4
confidence: 1
---
# Summary

Searched the Hermes agent source to understand how SKILLS_DIR and external skills directories are resolved. Confirmed SKILLS_DIR is derived from HERMES_HOME in skills_tool.py and that get_external_skills_dirs lives in agent/skill_utils.py, imported and invoked at multiple call sites in skills_tool.py. This matters because profile-scoped HERMES_HOME can change at runtime, making the module-level SKILLS_DIR potentially stale.

## Facts
- HERMES_HOME = get_hermes_home() is defined at skills_tool.py:143
- SKILLS_DIR = HERMES_HOME / "skills" is defined at skills_tool.py:144; _SKILLS_DIR_AT_IMPORT caches it at line 145
- get_external_skills_dirs() -> List[Path] is defined at agent/skill_utils.py:533
- skills_tool.py imports get_external_skills_dirs from agent.skill_utils and calls it at lines 591-592, 703, 725, 1226, and 1250
- Comment at skills_tool.py:716-717 notes module-level SKILLS_DIR can be stale in long-lived runtimes; live profile HERMES_HOME is preferred

## Concepts
- SKILLS_DIR
- HERMES_HOME
- get_external_skills_dirs
- profile-scoped skills directory resolution

## Files
- `/Users/davec/.hermes/hermes-agent/tools/skills_tool.py`
- `/Users/davec/.hermes/hermes-agent/agent/skill_utils.py`

_Importance: 4 · Confidence: 1_
