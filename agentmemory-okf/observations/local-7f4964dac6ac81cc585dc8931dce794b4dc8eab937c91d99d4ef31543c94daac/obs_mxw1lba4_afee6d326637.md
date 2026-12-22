---
type: CommandRun
title: Show kanban task t_a432cdc0 details
description: kanban_show tool call returned task metadata and worker context
resource: agentmemory://observation/obs_mxw1lba4_afee6d326637
tags: ["Kanban task management", "web/RSS collector", "task dependency", "canonical URL dedupe", "commandrun"]
timestamp: 2026-12-20T16:10:18.844347+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 3
confidence: 1
---
# Summary

A kanban_show call retrieved task t_a432cdc0, which is a todo item to implement a generic web/RSS source collector. The task has an unsatisfied parent (t_5539956c) that is currently running, so it is blocked. The task description outlines a robust feed/HTML collector with dedupe, error isolation, and state persistence. This matters because it defines the next unit of work in the data ingestion pipeline and its dependencies must complete first.

## Facts
- Task ID: t_a432cdc0
- Title: Implement generic web/RSS source collector
- Status: todo, assignee: default, workspace_kind: scratch
- Parent task t_5539956c is running (unsatisfied); children: t_8742a3cd, t_88f1e873
- Task body: build web collector for configured web URLs; RSS/Atom detection with HTML fallback; normalize to Reddit collector contract; include/exclude keywords; per-source max items and delay; canonical URL dedupe; persist state; handle timeouts/non-200/malformed feeds without aborting
- Acceptance criteria: dry-run works with one RSS feed and one static HTML page; canonical URL dedupe works; per-source failures logged without crashing other sources
- Tool call succeeded (status ok, duration 18ms, no error)

## Concepts
- Kanban task management
- web/RSS collector
- task dependency
- canonical URL dedupe

_Importance: 3 · Confidence: 1_
