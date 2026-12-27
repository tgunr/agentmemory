---
type: CommandRun
title: Git history, hooks, and worktree inspection in hermes-agent
description: Inspected 5 commits, pre-commit hook status, and git worktree layout
resource: agentmemory://observation/obs_muf7faay_b16cfce55b44
tags: ["git submodule", "git worktree", "git log inspection", "pre-commit hook", "commandrun"]
timestamp: 2026-09-24T07:22:23.332989+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to inspect recent git history, check for a pre-commit hook, and list git worktrees in the hermes-agent repository. The repository appears to be a git submodule (nested under .git/modules), has no pre-commit hook file, and includes a detached worktree for foil-mailman under .kilo/worktrees.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- 5 commits inspected, all dated 2026-06-15: docs /shell slash command, test(cli) /shell slash command, BlueBubbles reactions + timestamps, BlueBubbles reaction tests, minimum context window enforcement
- .git/hooks/pre-commit reports "Not a directory", indicating a submodule/nested git layout
- Git toplevel: /Users/davec/.hermes/hermes-agent
- Git module path: /Users/davec/.hermes/.git/modules/hermes-agent on branch main (eb8960fead)
- Additional worktree: /Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman (detached HEAD, 8630981230)

## Concepts
- git submodule
- git worktree
- git log inspection
- pre-commit hook

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/Users/davec/.hermes/.git/modules/hermes-agent`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman`

_Importance: 4 · Confidence: 1_
