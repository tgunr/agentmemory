---
type: task
title: Build opportunity classifier and lead scorer
description: Kanban task t_2f9f127b retrieved via kanban_show
resource: agentmemory://observation/obs_mxw1lbe8_68d4333eca17
tags: ["kanban task", "opportunity classifier", "lead scoring", "versioned prompts", "JSONL fixtures", "task"]
timestamp: 2026-12-20T16:10:18.992835+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 3
confidence: 1
---
# Summary

The post_tool_call hook returned the kanban task t_2f9f127b for an opportunity classifier and lead scorer. The task is assigned to the free profile, is currently todo, and is blocked by parent task t_5539956c which is still running. The spec defines lead classification criteria, structured output schema, and testing requirements using fixtures and negative examples.

## Facts
- Task ID: t_2f9f127b, title: Build opportunity classifier and lead scorer, status: todo, assignee: free
- Parent task t_5539956c is running; children are t_8742a3cd and t_88f1e873
- Classifier scores leads 0-100 using topics/skills match, intent strength, recency, and sellable solution plausibility
- Structured output fields: url, title, source, summary, problem, suggested_solution, skills_matched, score, why
- Uses free profile/models for prompts; prompts/config in versioned files; test with fixtures including negative examples
- Hook tool kanban_show (call_59fd5a142d1f899aa33df06e) returned ok in 19ms

## Concepts
- kanban task
- opportunity classifier
- lead scoring
- versioned prompts
- JSONL fixtures

_Importance: 3 · Confidence: 1_
