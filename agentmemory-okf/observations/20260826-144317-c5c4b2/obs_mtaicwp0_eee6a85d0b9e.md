---
type: Search
title: Skill command patterns located in skill_commands.py
description: search_files found 38 matches for scan/get/resolve command patterns
resource: agentmemory://observation/obs_mtaicwp0_eee6a85d0b9e
tags: ["skill commands", "slash command resolution", "command caching", "search"]
timestamp: 2026-08-26T19:49:54.945754+00:00
source: agentmemory
session_id: 20260826_144317_c5c4b2
importance: 3
confidence: 1
---
# Summary

A search across skill_commands.py located 38 matches covering the skill command scanning, caching, resolution, and splitting logic. The module caches slash-command mappings keyed by platform and home directory, with scan_skill_commands() repopulating the cache and get_skill_commands() serving it when unchanged. Helpers resolve skill keys from /slug input and split stacked command strings.

## Facts
- File searched: /Users/davec/.hermes/hermes-agent/agent/skill_commands.py
- Pattern used: scan_skill_commands|def get_skill_commands|command\s*[:=]|COMMAND|skill_command
- Total match count: 38
- Module state: _skill_commands dict, _skill_commands_platform, _skill_commands_home cache variables at lines 25-27
- scan_skill_commands() defined at line 424; repopulates the global command cache keyed by platform and home
- get_skill_commands() defined at line 550; returns cached commands if platform/home unchanged, otherwise rescans
- resolve_skill_command_key(command) at line 642 resolves /slug keys; skills stored with hyphens
- split_stacked_skill_commands(rest) at line 725 parses stacked command tokens into canonical keys

## Concepts
- skill commands
- slash command resolution
- command caching

## Files
- `/Users/davec/.hermes/hermes-agent/agent/skill_commands.py`

_Importance: 3 · Confidence: 1_
