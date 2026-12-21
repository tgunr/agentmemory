---
type: FileRead
title: Loaded kanban skill reference on subagent-driven development
description: Skill reference defines per-task fresh subagents plus two-stage review workflow
resource: agentmemory://observation/obs_muqkoeb2_b5cc4afa2349
tags: ["subagent-driven development", "two-stage review", "spec compliance review", "code quality review", "delegate_task", "test-driven development (TDD)", "kanban skill", "implementation plan execution", "fileread"]
timestamp: 2026-10-02T06:18:51.372602+00:00
source: agentmemory
session_id: 20261002_011838_908e51
importance: 7
confidence: 1
---
# Summary

This read loaded the kanban skill's subagent-driven development reference, which prescribes executing an implementation plan by dispatching a fresh subagent per task with a gated two-stage review. Each task flows through an implementer subagent (TDD, commit), then a spec compliance reviewer, then a code quality reviewer, with fixes required before advancing. The skill mandates reading the plan once and passing full task text into subagent context rather than having subagents read the plan file.

## Facts
- Tool call: skill_view with name "kanban" and file_path "references/subagent-driven-development.md"; returned success=true.
- Core principle: fresh subagent per task + two-stage review (spec then quality) yields high quality and fast iteration.
- Use when an implementation plan exists, tasks are mostly independent, spec/quality compliance matters, and automated review between tasks is desired.
- Step 1: Read the plan ONCE, extract all task text upfront, and create a todo list of task ids/content/status.
- Subagents should NOT read the plan file; full task text is provided directly in their context.
- Per-task step 1: dispatch an implementer via delegate_task with full task spec, TDD steps (write failing test, verify FAIL, minimal implementation, verify PASS, run full suite, commit), and project context; toolsets ['terminal', 'file'].
- Per-task step 2: dispatch a spec compliance reviewer (toolsets ['file']) checking requirements implemented, file paths, function signatures, behavior, and no scope creep; outputs PASS or specific gaps.
- If spec gaps are found: fix them and re-run spec review; continue only when spec-compliant.
- Per-task step 3: dispatch a code quality reviewer after spec compliance passes, checking conventions/style, error handling, naming, and test coverage.
- Example paths used in the reference: docs/plans/feature-plan.md, src/models/user.py, tests/models/test_user.py, src/app.py, src/models/.

## Concepts
- subagent-driven development
- two-stage review
- spec compliance review
- code quality review
- delegate_task
- test-driven development (TDD)
- kanban skill
- implementation plan execution

## Files
- `references/subagent-driven-development.md`

_Importance: 7 · Confidence: 1_
