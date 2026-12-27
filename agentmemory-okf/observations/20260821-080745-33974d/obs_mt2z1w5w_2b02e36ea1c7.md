---
type: Search
title: Searching Hermes for skill/command scanner implementation
description: grep over ~/.hermes for slash command and skill scanning patterns
resource: agentmemory://observation/obs_mt2z1w5w_2b02e36ea1c7
tags: ["slash command registry", "skill scanning", "skills hub", "AST deep scan", "quarantine workflow", "search"]
timestamp: 2026-08-21T13:15:05.104650+00:00
source: agentmemory
session_id: 20260821_080745_33974d
importance: 4
confidence: 1
---
# Summary

A grep was run to locate how the Hermes agent registers and scans slash commands and skills. The results point to skills_hub.py, skills_tool.py, skill_usage.py, and hermes_constants.py as the relevant implementation sites, while most hits were unrelated Python standard library command registration. This establishes where command/skill wiring lives for further investigation.

## Facts
- Search targeted patterns: "scan.*skill", "register.*command", "slash.*command", "command.*registry", "get_commands", "list_commands" under ~/.hermes with *.py, excluding node_modules, __pycache__, and .curator.
- /Users/davec/.hermes/scripts/am.py documents the "/am ..." slash command in the chat UI.
- /Users/davec/.hermes/hermes-agent/hermes_constants.py:23 references the "/help" command registry and notes it must be kept in sync.
- /Users/davec/.hermes/hermes-agent/tools/skills_hub.py is used by hermes_cli/skills_hub.py for CLI commands and the "/skills" slash command; contains a repo-root fallback scan at line 1982 and quarantine-to-skills move at line 3948.
- /Users/davec/.hermes/hermes-agent/tools/skills_tool.py scans skill directories, appending active_skills_dir and get_external_skills_dirs() at lines 710-711, and notes one scandir per directory catching add/remove in categories (line 95).
- /Users/davec/.hermes/hermes-agent/tools/skill_usage.py notes slash commands like "plan" powering "/plan"; a missing one turns the slash command into "Unknown command" with no user signal (lines 60-62).
- /Users/davec/.hermes/hermes-agent/tools/skills_ast_audit.py:120 defines an "AST deep scan" header per skill.
- /Users/davec/.hermes/hermes-agent/tools/plugin_guard.py:8 notes Hermes already scans hub-installed skills.
- Results were truncated after ~30 lines, mostly matching tkinter/distutils command registration noise.

## Concepts
- slash command registry
- skill scanning
- skills hub
- AST deep scan
- quarantine workflow

## Files
- `/Users/davec/.hermes/scripts/am.py`
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`
- `/Users/davec/.hermes/hermes-agent/tools/skills_hub.py`
- `/Users/davec/.hermes/hermes-agent/tools/skills_tool.py`
- `/Users/davec/.hermes/hermes-agent/tools/skill_usage.py`
- `/Users/davec/.hermes/hermes-agent/tools/skills_ast_audit.py`
- `/Users/davec/.hermes/hermes-agent/tools/plugin_guard.py`

_Importance: 4 · Confidence: 1_
