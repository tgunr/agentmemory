---
type: FileRead
title: Read task body file for bottom-rail context testing task
description: Task description covering gateway/profile/project rendering and switching tests
resource: agentmemory://observation/obs_muo1l9ss_27a99d8de77f
tags: ["bottom-rail context", "project switching", "automated testing", "integration tests", "fileread"]
timestamp: 2026-09-30T11:49:00.497012+00:00
source: agentmemory
session_id: 20260930_061009_865b1d
importance: 4
confidence: 1
---
# Summary

Read a task body file containing requirements for testing bottom-rail context and project switching functionality. The task covers rendering of gateway/profile/project, popup interactions, project loading and switching, plus edge cases like missing context, loading states, empty lists, failed requests, and rejected selections.

## Facts
- File path: /tmp/t_107d4634_body.txt
- Task: Add or update automated tests for bottom-rail rendering of gateway, profile, and project
- Scope includes opening project popup, loading profile-specific project choices, switching projects, updating displayed context after switch
- Edge cases: missing context, loading, empty project lists, failed project requests, rejected selections
- Must run relevant existing test suite and fix regressions caused by new flow
- Acceptance: main successful path covered, edge cases at appropriate unit/integration level, all relevant checks pass

## Concepts
- bottom-rail context
- project switching
- automated testing
- integration tests

## Files
- `/tmp/t_107d4634_body.txt`

_Importance: 4 · Confidence: 1_
