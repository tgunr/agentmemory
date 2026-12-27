---
type: CommandRun
title: Terminal command blocked by background review policy
description: grep on ~/.hermes/skills/software-development/hermes-desktop/SKILL.md denied; only skill_* tools allowed
resource: agentmemory://observation/obs_mxm9u4cx_e434b897f3d9
tags: ["tool whitelist policy", "background review", "skill file access", "commandrun"]
timestamp: 2026-12-13T20:03:24.945423+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 5
confidence: 1
---
# Summary

A terminal grep command attempting to read ~/.hermes/skills/software-development/hermes-desktop/SKILL.md was denied by the background review system because terminal is not permitted in this context. Only skill_view, skills_list, read_file, search_files for reading, and skill_manage for modifications are allowed. The command was searching for performance-diagnostic markers and version 1.3.0 in the skill file.

## Facts
- Tool: terminal; status: blocked; is_error: true; duration_ms: 0
- Denied command: grep -n "Diagnosing a slow\|Dangling no-op\|Passive read: no warm\|sandbox_extension_issue\|macos_signing_identity\|GOT ITMARKER\|## Introspect the LIVE" ~/.hermes/skills/software-development/hermes-desktop/SKILL.md | head; echo ====; grep -n "1.3.0" ~/.hermes/skills/software-development/hermes-desktop/SKILL.md
- Policy message: terminal is non-whitelisted; allowed here are skill_view/skills_list/read_file/search_files to read, skill_manage(action='patch'|...) to change skills
- Task ID: 0990d70a-f895-4124-b4e0-5195a1d242ef; tool_call_id: call_01a27100c11177c080db29bf

## Concepts
- tool whitelist policy
- background review
- skill file access

## Files
- `~/.hermes/skills/software-development/hermes-desktop/SKILL.md`

_Importance: 5 · Confidence: 1_
