---
type: CommandRun
title: kanban_show returned task t_2f9f127b details
description: Opportunity classifier and lead scorer task is running under profile free
resource: agentmemory://observation/obs_mxw1ugye_f06a6469ed33
tags: ["kanban task state", "lead scoring", "opportunity classifier", "structured output", "commandrun"]
timestamp: 2026-12-20T16:17:26.102458+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

The kanban_show tool returned full details for task t_2f9f127b, which is currently running (run 182) under the free profile. The task is to build an opportunity classifier and lead scorer that produces structured output with url, title, source, summary, problem, suggested_solution, skills_matched, score, and why, tested with fixtures including negative examples.

## Facts
- Task ID: t_2f9f127b, title: Build opportunity classifier and lead scorer
- Status: running, assignee: free, workspace: scratch at /home/davec/.hermes/kanban/workspaces/t_2f9f127b
- Active run ID 182 using profile free, started at 1797783376, no end time yet
- Parent task: t_5539956c; children: t_8742a3cd, t_88f1e873
- Task body: classify normalized items as opportunities and score leads 0-100 using topic/skill match, intent strength, recency, and solution plausibility
- Required structured output fields: url, title, source, summary, problem, suggested_solution, skills_matched, score, why
- Acceptance: fixture set yields ranked leads; classifier runs independently on sample JSONL; no hallucinated URLs

## Concepts
- kanban task state
- lead scoring
- opportunity classifier
- structured output

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b`

_Importance: 4 · Confidence: 1_
