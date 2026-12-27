---
type: CommandRun
title: Set model override to subq-savant-latest on Hermes kanban tasks
description: Bulk-applied provider/model override to ready/todo/running tasks lacking one
resource: agentmemory://observation/obs_mxueakty_11dcbfe0cba2
tags: ["Hermes kanban", "model override", "task dispatch", "subq provider", "commandrun"]
timestamp: 2026-12-19T12:30:20.662940+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 5
confidence: 1
---
# Summary

A bulk operation iterated over ready, todo, and running kanban tasks, applying the subq-savant-latest model override (provider subq) to those that lacked one. Four running tasks were updated; the final listing confirms eight active tasks now carry the override, which takes effect on next dispatch.

## Facts
- Command ran hermes kanban list for statuses ready, todo, running and filtered tasks without model_override
- Set model override subq:subq-savant-latest on 4 running tasks: t_cfb53eb2, t_73196033, t_b686a659, t_9f86a4a2
- Final state shows 8 active tasks (ready/todo/running) all with model_override subq-savant-latest
- Task subjects include PopClip Extension, Amazon access, and related implementation/design tasks
- Override applies on next dispatch per command output

## Concepts
- Hermes kanban
- model override
- task dispatch
- subq provider

_Importance: 5 · Confidence: 1_
