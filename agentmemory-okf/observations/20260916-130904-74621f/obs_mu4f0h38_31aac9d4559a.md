---
type: Error
title: kanban_show tool failure
description: Missing required task_id parameter
resource: agentmemory://observation/obs_mu4f0h38_31aac9d4559a
tags: ["error handling", "environment variables", "kanban management", "error"]
timestamp: 2026-09-16T18:09:21.281173+00:00
source: agentmemory
session_id: 20260916_130904_74621f
importance: 2
confidence: 1
---
# Summary

An attempt to display a kanban task failed because the task_id was not provided. This indicates that the tool requires explicit context or an environment variable to function.

## Facts
- The kanban_show tool was called without any arguments
- The tool requires a task_id parameter
- An alternative configuration method is setting HERMES_KANBAN_TASK in the environment

## Concepts
- error handling
- environment variables
- kanban management

_Importance: 2 · Confidence: 1_
