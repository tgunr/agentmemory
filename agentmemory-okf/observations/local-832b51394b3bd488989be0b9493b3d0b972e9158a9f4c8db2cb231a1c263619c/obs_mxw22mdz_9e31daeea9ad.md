---
type: Error
title: tool_call invocation failed: missing 'name' field
description: post_tool_call hook returned error for malformed tool call
resource: agentmemory://observation/obs_mxw22mdz_9e31daeea9ad
tags: ["tool_call schema validation", "todo/task management", "lead classification pipeline", "error"]
timestamp: 2026-12-20T16:23:46.391190+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 4
confidence: 1
---
# Summary

A tool_call invocation failed because the calls[0] object was missing a required 'name' field, preventing the todo list update from being recorded. The payload included 10 tasks for building a lead classification system, spanning prompt templates, model clients, scoring, classifier/pipeline, CLI extensions, fixtures, tests, live demo, and kanban completion. This is a schema validation error in the tool call layer, not a business logic failure.

## Facts
- Error message: tool_call calls[0] requires a 'name'
- Task ID: a6e7c928-02a0-49ff-99ff-3c796c031d9d
- Tool call ID: call-a767b217-fa4d-4daa-84bf-a4b234f08cc6
- Duration: 2196 ms
- Tool name: tool_call
- Input contained 10 todo items for a lead classification project (prompt templates, model_client.py, scoring.py, classifier.py, pipeline.py, CLI, fixtures, tests, live demo, kanban completion)
- All todos had priority high except todo 9 (medium); todo 1 was in_progress, rest pending

## Concepts
- tool_call schema validation
- todo/task management
- lead classification pipeline

## Files
- `prompts/v1/*`
- `model_client.py`
- `scoring.py`
- `classifier.py`
- `pipeline.py`
- `__init__.py`
- `__main__.py`
- `sample_input.jsonl`

_Importance: 4 · Confidence: 1_
