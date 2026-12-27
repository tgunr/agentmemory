---
type: FileRead
title: Viewed kanban-orchestrator skill playbook
description: Decomposition playbook + anti-temptation rules for orchestrator profile
resource: agentmemory://observation/obs_muqibx9r_85458245bca4
tags: ["Kanban orchestration", "Multi-agent decomposition", "Profile discovery", "Anti-temptation rules", "fileread"]
timestamp: 2026-10-02T05:13:10.188813+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 6
confidence: 1
---
# Summary

The kanban-orchestrator skill was viewed successfully. It provides a decomposition playbook for orchestrator profiles, emphasizing that profiles are user-configured (no default roster), requiring Step 0 profile discovery before fan-out, listing criteria for when to use the board vs delegate_task, and enforcing anti-temptation rules against executing work directly.

## Facts
- Skill kanban-orchestrator v3.0.0, platforms linux/macos/windows, environment kanban
- Tags: kanban, multi-agent, orchestration, routing; related skill: kanban-worker
- Profiles are user-configured, not a fixed roster; no default specialist roster exists
- Step 0: discover available profiles before planning via `hermes profile list`, `kanban_list`, or asking user
- Unknown assignee names silently fail and cards sit in ready forever; dispatcher does not autocorrect
- Board tasks warranted for multi-specialist, crash-survivable, human-in-loop, parallel, review-iteration, or audit-trail scenarios
- Anti-temptation: orchestrator must not execute work itself; create Kanban task and assign for every concrete task
- Core worker lifecycle auto-injected via KANBAN_GUIDANCE system-prompt block

## Concepts
- Kanban orchestration
- Multi-agent decomposition
- Profile discovery
- Anti-temptation rules

## Files
- `skills/kanban-orchestrator/SKILL.md`

_Importance: 6 · Confidence: 1_
