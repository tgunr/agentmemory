---
type: task
title: Kanban task t_88f1e873 daily job scanner status and decomposition
description: kanban_show result showing todo status, 5 child tasks, and upstream classifier context
resource: agentmemory://observation/obs_mxw2oqcj_4fe54bdf56fb
tags: ["kanban task decomposition", "opportunity classifier", "lead scorer", "versioned prompts", "hermes CLI", "task"]
timestamp: 2026-12-20T16:40:57.955748+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 5
confidence: 1
---
# Summary

The kanban task t_88f1e873 "Daily job scanner" remains in todo state because parent task t_8742a3cd is still running. The task was auto-decomposed into five subtasks. Worker context reveals an upstream classifier task that built an opportunity classifier and lead scorer using versioned prompts and a free model, with specific scoring weights, output schema, and passing test coverage.

## Facts
- Task t_88f1e873 "Daily job scanner" status todo, assignee default, workspace scratch, created by admin
- Task decomposed into children t_5539956c, t_c9a13b5c, t_a432cdc0, t_2f9f127b, t_8742a3cd; root wakes when all children complete
- Unsatisfied parent t_8742a3cd status running blocks root task execution
- Parent t_2f9f127b completed 1m ago: built opportunity classifier and lead scorer on config layer
- Classifier uses versioned prompt prompts/v1 sent to kilo-auto/free via hermes CLI; runs offline heuristic or live model
- Scoring 0-100: topic/skill match 35 + intent 30 + recency 20 + sellable plausibility 15
- Output schema: url, title, source, summary, problem, suggested_solution, skills_matched, score, why
- 101 stdlib tests pass; 12 mixed fixture items yield 7 ranked leads, 5 negatives skipped
- Model override kilo-auto/efficient, provider override kilocode, completion contract local-only

## Concepts
- kanban task decomposition
- opportunity classifier
- lead scorer
- versioned prompts
- hermes CLI

_Importance: 5 · Confidence: 1_
