---
type: file_edit
title: Patch kanban-worker and kanban-orchestrator skills with commit and tests-first rules
description: skill_manage applied 3 patches to agent skills; all succeeded
resource: agentmemory://observation/obs_muqivjqb_cf2899e51673
tags: ["skill_manage patching", "agent skills", "commit before close", "shared workspace safety", "tests-first acceptance criteria", "raw evidence handoffs", "kanban workflow", "file_edit"]
timestamp: 2026-10-02T05:28:25.761814+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The agent updated two agent skills (kanban-worker and kanban-orchestrator) via skill_manage to enforce safer completion behavior. The kanban-worker patches require committing uncommitted work before closing or blocking tasks in shared workspaces, while the orchestrator patch adds tests-first, falsifiable acceptance criteria and raw evidence requirements for task handoffs. All three patches applied successfully.

## Facts
- Patched kanban-worker skill: added a "Commit before you close" section requiring committing uncommitted work to the task branch (wip: message acceptable) before kanban_complete/kanban_block, especially when a shared dir: or worktree workspace could be read by other runs, verified with git status --porcelain.
- Patched kanban-worker skill: added rule that completing a task not actually finished is wrong (block it instead) and that completing or blocking while leaving uncommitted work in a shared (dir: / worktree) workspace requires committing first.
- Patched kanban-orchestrator skill: added "Falsifiable acceptance criteria (tests-first)" section with guidance: name the observable surface (endpoints, CLI invocations, module functions), give the command and expected output, require failing tests first on implementation cards (write test, watch it fail, then implement) to catch ImportError-style issues early, and require raw evidence (exact command plus output) in handoffs so reviewers can re-run rather than accepting pass counts alone for high-stakes cards.
- skill_manage result reported success: true, operations_applied: 3, with all three patches returning success: true and file_path null.

## Concepts
- skill_manage patching
- agent skills
- commit before close
- shared workspace safety
- tests-first acceptance criteria
- raw evidence handoffs
- kanban workflow

_Importance: 5 · Confidence: 1_
