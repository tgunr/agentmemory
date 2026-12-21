---
type: CommandRun
title: Git branch comparison and PYTHONPATH strip commit search
description: Ran in /Users/davec/.hermes/hermes-agent
resource: agentmemory://observation/obs_munwy507_d80afa7d6ee2
tags: ["git cherry", "git log -S", "git hooks", "PYTHONPATH strip", "commandrun"]
timestamp: 2026-09-30T09:39:02.741863+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 4
confidence: 1
---
# Summary

Investigated git state of the hermes-agent repository to check for local-only commits and find prior commits that strip PYTHONPATH from environment. No git hooks are configured. Five commits exist on local that are not on main. Two prior commits in main/all branches strip PYTHONPATH from subprocess environments, relevant to the PYTHONPATH investigation.

## Facts
- Working directory: /Users/davec/.hermes/hermes-agent
- .git/hooks directory exists but lists no hook files
- No pre-commit hook content was found
- git cherry main local shows 5 commits only on local branch: 3ea6b2448, 73679751d, a9af47325, 5dd05917e, 99942cf91
- Commit 4fdaadd907 "fix(openviking): strip PYTHONPATH from autostarted server child env (#78153)" found in main/all branches
- Commit 47fd2eb7c8 "fix(browser): strip PYTHONPATH/PYTHONHOME from browser-use CLI subprocess env" found in main/all branches

## Concepts
- git cherry
- git log -S
- git hooks
- PYTHONPATH strip

## Files
- `/Users/davec/.hermes/hermes-agent/.git/hooks/pre-commit`

_Importance: 4 · Confidence: 1_
