---
type: Observation
title: Memory replace operation failed — no matching entry
description: hermes-agent git worktree/branch guidance update attempt
resource: agentmemory://observation/obs_mu6yzn7c_0af74af5a5f1
tags: ["git worktree", "branch management", "memory store", "pre-commit hook", "observation"]
timestamp: 2026-09-18T13:04:07.218953+00:00
source: agentmemory
session_id: 20260918_062807_fd8fc1
importance: 3
confidence: 1
---
# Summary

A memory store update attempted to replace outdated git branch guidance for the hermes-agent repository, but the old text did not match any existing entry, so the entire batch was rolled back with no changes applied. The intended replacement would have clarified that hermes-agent is a git worktree where `main` tracks origin/NousResearch and the `local`/`tg/local` branch has diverged ~16 commits and is not fast-forwardable, with a pre-commit hook blocking commits on origin-tracking branches.

## Facts
- Tool: memory, action: replace, target: user — batch is all-or-nothing, no operations applied
- Old text (no match): "Git work in ~/.hermes/hermes-agent targets the branch literally named `local` — commit there, never create new branches for routine commits."
- New text would document: hermes-agent repo is a worktree (~/.hermes/.git/modules/hermes-agent); `main` tracks origin/NousResearch (thousands ahead); `local` = tg/local fork branch, diverged ~16 unique commits, far behind main — NOT fast-forwardable; pre-commit hook blocks commits on origin-tracking branches; quick-command arg-substitution fix left uncommitted pending user choice (2026-09-18)
- Error message: Operation 1 (replace): no entry matched the specified old text

## Concepts
- git worktree
- branch management
- memory store
- pre-commit hook

## Files
- `~/.hermes/hermes-agent`
- `~/.hermes/.git/modules/hermes-agent`

_Importance: 3 · Confidence: 1_
