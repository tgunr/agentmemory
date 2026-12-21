---
type: CommandRun
title: Confirmed openwarp and OpenWarp file trees are identical
description: post_tool_call terminal check comparing case-variant project directories
resource: agentmemory://observation/obs_mumzjr33_e5c39a31e494
tags: ["file inventory comparison", "symlink", ".claude/skills", "commandrun"]
timestamp: 2026-09-29T18:04:04.187126+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 3
confidence: 1
---
# Summary

A shell command listed the .claude directories and compared file inventories for case-variant paths openwarp and OpenWarp. The results show matching configurations and identical full trees (7766 entries each), indicating the two directories are mirrors or copies rather than divergent versions.

## Facts
- Both openwarp/.claude and OpenWarp/.claude contain settings.json (3 bytes), statusline.sh (620 bytes, executable), and a skills symlink pointing to ../.agents/skills.
- Excluding target and .git directories, each directory inventory contains 7766 entries.
- diff of /tmp/inv-openwarp.txt and /tmp/inv-OpenWarp.txt reported no differences, printing FILE LISTS IDENTICAL.

## Concepts
- file inventory comparison
- symlink
- .claude/skills

## Files
- `openwarp/.claude/skills`
- `OpenWarp/.claude/skills`

_Importance: 3 · Confidence: 1_
