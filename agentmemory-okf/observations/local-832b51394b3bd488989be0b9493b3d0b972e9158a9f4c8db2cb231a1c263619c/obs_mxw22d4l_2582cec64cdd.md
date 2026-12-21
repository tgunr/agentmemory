---
type: Error
title: todo_list validation failed: missing required 'id' at todos[9]
description: Tool call blocked due to argument schema violation
resource: agentmemory://observation/obs_mxw22d4l_2582cec64cdd
tags: ["todo_list tool schema validation", "required field validation", "argument validation error", "error"]
timestamp: 2026-12-20T16:23:34.389181+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 3
confidence: 1
---
# Summary

A post_tool_call hook reported that the todo_list tool call was blocked because argument validation failed at index 9 of the todos array. The required 'id' property was missing from the todo item schema. The task list included 10 items covering prompt templates, model clients, scoring, classification pipeline, CLI, fixtures, tests, and kanban completion, but none supplied the mandatory id field.

## Facts
- Tool 'todo_list' was NOT invoked due to argument validation failure
- Validation error at arguments.todos[9]: required property 'id' is missing
- Schema requires each todo item to have: id (string), content (string), status (enum: pending/in_progress/completed/cancelled)
- todos payload contained 10 items but none included the required 'id' field
- task_id: a6e7c928-02a0-49ff-99ff-3c796c031d9d, tool_call_id: call-bcd349a1-7b45-4037-80b6-6b6ce62acc63
- The todos were passed as a JSON string rather than a native array

## Concepts
- todo_list tool schema validation
- required field validation
- argument validation error

_Importance: 3 · Confidence: 1_
