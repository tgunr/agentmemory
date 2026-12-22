---
type: CommandRun
title: Git diff and sentinel check for basic-memory files
description: Ran in /Users/davec/.startup to verify 56 files have sentinel markers
resource: agentmemory://observation/obs_mtg2unk9_3a146df389db
tags: ["git diff stat", "sentinel marker verification", "git status porcelain", "commandrun"]
timestamp: 2026-08-30T17:22:26.117810+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

Verified that the 56 basic-memory files should have sentinel markers per git agreement. The sample file session-initialized.md has the sentinel on both disk and HEAD, and git status shows it as clean. However, git diff stat shows 6 files in basic-memory/ are modified, suggesting some files diverge from the expected sentinel state.

## Facts
- git diff --stat -- basic-memory/ shows 6 files changed, 73 insertions, 37 deletions
- Modified files include API Keys and Tokens Index.md, Agent Prompt.md, Project Memory Retrieval Protocol.md, Project Memory Taxonomy Schema.md
- File basic-memory/summary/agentmemory/session-initialized.md has sentinel "bm-graph-links:start" on both disk (count: 1) and HEAD (count: 1)
- git status --porcelain for session-initialized.md returned empty (file is clean/unmodified)
- Command exit code: 0

## Concepts
- git diff stat
- sentinel marker verification
- git status porcelain

## Files
- `basic-memory/config/keys/API Keys and Tokens Index.md`
- `basic-memory/prompts/AI System Prompts/Cursor/Agent Prompt.md`
- `basic-memory/reference/Project Memory Retrieval Protocol.md`
- `basic-memory/reference/Project Memory Taxonomy Schema.md`
- `basic-memory/summary/agentmemory/session-initialized.md`

_Importance: 5 · Confidence: 1_
