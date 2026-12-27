---
type: file_write
title: Skill file written: references/bettertouchtool-ai.md
description: skill_manage wrote BTT AI assistant reference doc, then applied 2 patches
resource: agentmemory://observation/obs_mwcm1ugf_594f1b076e4f
tags: ["BetterTouchTool AI assistants", "macOS keychain URL binding", "Kilo AI gateway", "skill authoring conventions", "file_write"]
timestamp: 2026-11-11T21:07:56.648915+00:00
source: agentmemory
session_id: local-dd0218555f41343d159c312cfaa5b234baec2524d619034f5405e3290e928332
importance: 5
confidence: 1
---
# Summary

skill_manage wrote a BetterTouchTool AI assistants reference document to references/bettertouchtool-ai.md and applied two follow-up patches. The write succeeded with three advisory lint warnings: description too long (171 vs 60 char limit), missing '## When to Use' section, and missing platforms frontmatter for osascript-based scripts. All operations returned success; warnings are non-blocking authoring-convention findings.

## Facts
- Skill name: macos-integrations
- File path: references/bettertouchtool-ai.md
- Operations applied: 3 (1 write_file + 2 patch)
- Lint warning: description is 171 chars; skill index clips at 60, losing routing signal
- Lint warning: missing '## When to Use' section; skills need explicit trigger conditions near top
- Lint warning: scripts use POSIX-only osascript primitives but no platforms frontmatter declared
- Content covers BTT AI assistant config locations, keychain URL binding pitfall, and Kilo gateway setup

## Concepts
- BetterTouchTool AI assistants
- macOS keychain URL binding
- Kilo AI gateway
- skill authoring conventions

## Files
- `references/bettertouchtool-ai.md`

_Importance: 5 · Confidence: 1_
