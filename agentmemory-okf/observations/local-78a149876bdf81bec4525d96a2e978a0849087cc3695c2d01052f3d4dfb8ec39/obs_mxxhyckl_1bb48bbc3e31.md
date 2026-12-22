---
type: Error
title: process_manage rejected invalid action 'output'
description: post_tool_call hook validation failure
resource: agentmemory://observation/obs_mxxhyckl_1bb48bbc3e31
tags: ["process management", "tool argument validation", "terminal session control", "error"]
timestamp: 2026-12-21T16:36:07.077877+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

A post_tool_call observation shows that a call to process_manage with action 'output' was blocked because 'output' is not a valid enum value. The tool did not execute, and the agent should retry using one of the supported actions for session proc_191f2d51a7aa.

## Facts
- Invalid action 'output' was passed to process_manage; valid actions are list, poll, log, wait, kill, write, submit, close, handoff
- Target session_id was proc_191f2d51a7aa
- The tool was NOT invoked due to argument validation failure
- Agent must retry with arguments matching the process_manage parameters schema

## Concepts
- process management
- tool argument validation
- terminal session control

_Importance: 2 · Confidence: 1_
