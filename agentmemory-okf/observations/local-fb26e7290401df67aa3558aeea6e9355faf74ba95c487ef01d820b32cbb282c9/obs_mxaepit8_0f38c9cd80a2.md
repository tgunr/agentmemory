---
type: Error
title: Blocked patch tool call on skill file
description: post_tool_call hook denied non-whitelisted patch tool
resource: agentmemory://observation/obs_mxaepit8_0f38c9cd80a2
tags: ["skill_manage", "tool whitelist", "skill file patch", "error"]
timestamp: 2026-12-05T12:46:34.364884+00:00
source: agentmemory
session_id: local-fb26e7290401df67aa3558aeea6e9355faf74ba95c487ef01d820b32cbb282c9
importance: 5
confidence: 1
---
# Summary

A patch tool call was blocked by background review because the tool was not whitelisted in the current context. Only skill_view/skills_list/read_file/search_files are allowed to read, and skill_manage is required to change skills. The patch attempted to modify project tree documentation in a Hermes Desktop skill file but must use skill_manage instead.

## Facts
- Tool name: patch
- Status: blocked, is_error: true
- Target file: /Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md
- Error message: Background review denied non-whitelisted tool: patch. Allowed here: skill_view/skills_list/read_file/search_files to read, skill_manage(action='patch'|...) to change skills. Do not retry patch.
- Task ID: f57eac40-42b3-47e1-9757-dec922978cb7
- Tool call ID: call-8e39311b-ba02-43de-b256-208d2a1b933d
- The attempted edit changed documentation about project tree rendering and profile scoping

## Concepts
- skill_manage
- tool whitelist
- skill file patch

## Files
- `/Users/davec/.hermes/skills/software-development/hermes-desktop/SKILL.md`

_Importance: 5 · Confidence: 1_
