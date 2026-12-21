---
type: CommandRun
title: Git status, stash, and branch check in hermes-agent repo
description: Ran git status --short --branch, git stash list, and git branch -vv in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_mwhvj8x0_00ffc20f4ee6
tags: ["git status", "git stash", "branch tracking", "hermes-agent", "commandrun"]
timestamp: 2026-11-15T13:32:15.963920+00:00
source: agentmemory
session_id: local-636bc6af6dc730e6c8b010af53006adcbdb7354f33c3f775d2d8a59158ddfbe0
importance: 2
confidence: 1
---
# Summary

The agent inspected repository state to confirm working tree cleanliness and existing uncommitted work (stash) before further changes. The stash holds work on the same config commit as main, and a separate "local" branch carries 3 unpushed desktop-filter fixes.

## Facts
- Repository is clean on branch main, which is in sync with origin/main (main...origin/main).
- One stash entry exists: stash@{0} titled "WIP on main: 2cc84f321b chore(config): register auxiliary.compression.context_length".
- Local branch "local" is at commit e9e4cc2543, tracking origin/local, and is ahead by 3 commits.
- main points to commit 15578ef213, whose subject is "chore(config): register auxiliary.compression.context_length".
- The local branch's latest commit is "fix(desktop): offer Clear filters when the sidebar filters hide every chat".

## Concepts
- git status
- git stash
- branch tracking
- hermes-agent

## Files
- `/Users/davec/.hermes/hermes-agent`

_Importance: 2 · Confidence: 1_
