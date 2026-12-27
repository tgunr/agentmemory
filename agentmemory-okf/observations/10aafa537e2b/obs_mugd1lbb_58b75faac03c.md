---
type: CommandRun
title: Git log search for bang_shell commits across all branches
description: Ran in ~/.hermes/hermes-agent to find history touching bang_shell
resource: agentmemory://observation/obs_mugd1lbb_58b75faac03c
tags: ["git history search", "bang_shell sanitizer", "CLI security fix", "commandrun"]
timestamp: 2026-09-25T02:47:28.292186+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

The user ran a git log search in the hermes-agent repository to find all commits touching bang_shell across branches and tags. Results show bang_shell-related work spanning multiple feature branches, including a security fix tagged v2026.9.21 that fails closed without the bang shell sanitizer, plus refactoring and integration fixes on the py-modules-fix-102117 branch.

## Facts
- Command searched git history for '*bang_shell*' pattern across all refs using git log --all --oneline --source --remotes
- Found 10 commits touching bang_shell across multiple branches including origin/ethie-pm-clean, origin/ethie/pm, origin/dedup/i18n-common, origin/ci/pm-clean-final-f59dd0b310, and origin/ethie/py-modules-fix-102117
- Tag v2026.9.21 contains commit 7df20a670d: "fix(cli): fail closed without bang shell sanitizer"
- Branch origin/ethie/py-modules-fix-102117 has commit 5540860ca6: "fix(integration): bang_shell builds its env via build_subprocess_env()"
- Same branch has refactoring commits compacting bang_shell/archive_safe/__init__ layout and docstrings
- Commit d09dacf66a on origin/ethie-pm-clean purges 412 low-value tests on lane py10
- Commit 9f2ba1b74d merges 779 commits from origin/main into ethie/pm-clean
- Exit code was 0 with no errors

## Concepts
- git history search
- bang_shell sanitizer
- CLI security fix

## Files
- `~/.hermes/hermes-agent`

_Importance: 3 · Confidence: 1_
