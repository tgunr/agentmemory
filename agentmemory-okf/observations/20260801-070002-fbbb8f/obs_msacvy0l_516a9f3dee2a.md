---
type: Error
title: Skill creation failed: description too long
description: Attempted to create 'hermes-sidebar-project-scoping' skill
resource: agentmemory://observation/obs_msacvy0l_516a9f3dee2a
tags: ["skill management", "routing signal", "character limit constraints", "error"]
timestamp: 2026-08-01T12:37:03.034963+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 4
confidence: 1
---
# Summary

The agent attempted to register a new skill for debugging sidebar project scope issues, but the operation failed because the description exceeded the allowed character limit for the skill index. The description must be shortened to a single sentence under 60 characters to ensure proper routing.

## Facts
- The description "Debug sidebar project scope mismatches when clicking a project or adding a session." is 83 characters.
- System constraints require descriptions to be < 60 characters to prevent truncation in the skill index.
- Truncation destroys the routing signal for the agent.

## Concepts
- skill management
- routing signal
- character limit constraints

_Importance: 4 · Confidence: 1_
