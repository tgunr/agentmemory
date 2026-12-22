---
type: Error
title: kanban_show failed: task not found
description: Tool call returned error for task local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd
resource: agentmemory://observation/obs_mxw2oj8a_447b1db949bc
tags: ["kanban board task lookup", "task not found error", "kanban_show", "error"]
timestamp: 2026-12-20T16:40:48.730673+00:00
source: agentmemory
session_id: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b
importance: 2
confidence: 1
---
# Summary

A kanban_show tool call attempted to retrieve a task by ID but failed because the task does not exist in the kanban system. The error was returned after 17ms with no task data, indicating the referenced task ID may have been deleted, never created, or mistyped.

## Facts
- Tool name: kanban_show
- Task ID requested: local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd
- Tool call ID: call_4991e5bfb11271c95139c1f0
- Parent task ID: 67259add-11f7-4dcd-8262-6165450b096f
- Duration: 17ms
- Error message: task local-58fd568834fde3156e22263aad067203a99c3a85e37c5b746024abdc453d8afd not found
- Status: error, is_error: true
- Turn ID: local-65caae594be4f335607465b9bcd81e42fc2acf25557cce807a49bf214d467f3b:67259add-11f7-4dcd-8262-6165450b096f:9edc839f

## Concepts
- kanban board task lookup
- task not found error
- kanban_show

_Importance: 2 · Confidence: 1_
