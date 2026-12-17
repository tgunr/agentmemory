---
type: Error
title: execute_code blocked by security policy
description: Attempt to run web search via arbitrary Python execution failed
resource: agentmemory://observation/obs_mumoqcot_8ff813f4974f
tags: ["security policy", "arbitrary code execution", "unattended session restrictions", "error"]
timestamp: 2026-09-29T13:01:16.344277+00:00
source: agentmemory
session_id: cron_a9b330e497a5_20260929_080050
importance: 5
confidence: 1
---
# Summary

The agent attempted to perform a web search by writing a custom Python script within the execute_code tool. The system blocked this action due to security restrictions against running arbitrary code that could potentially bypass shell checks or run unauthorized background tasks.

## Facts
- The user attempted to use the execute_code tool to run a web search via hermes_tools.web_search.
- The execution was blocked because execute_code allows arbitrary local Python and subprocess calls.
- The error message indicates that such code is disallowed in unattended sessions to prevent unauthorized cron jobs or background processes.

## Concepts
- security policy
- arbitrary code execution
- unattended session restrictions

_Importance: 5 · Confidence: 1_
