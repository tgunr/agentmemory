---
type: CommandRun
title: web_search TypeError on list indexing
description: execute_code with hermes_tools.web_search failed due to incorrect data structure assumption
resource: agentmemory://observation/obs_mtsvwgc9_ffa40718f93f
tags: ["web_search", "TypeError list indexing", "hermes_tools", "API response parsing", "commandrun"]
timestamp: 2026-09-08T16:28:53.043053+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 3
confidence: 1
---
# Summary

An execute_code call attempted to search for agent memory via hermes_tools.web_search but crashed with a TypeError because the response structure was a list where the code expected a dict. The code contained duplicate search blocks. No useful output was produced; the error indicates the web_search return shape does not match the assumed nested dict access pattern.

## Facts
- Tool: execute_code, code used hermes_tools.web_search with query "hermes agentmemory memory"
- Error: TypeError: list indices must be integers or slices, not str at line 5
- Code assumed memory_result["data"]["web"]["data"][0]["title"] but "data" was a list, not a dict
- The search logic block was duplicated twice in the code
- Kernel: reused=true, remote=true, execution_count=7, duration=22.84s
- Traceback file: /private/tmp/hermes_rkernel_768cfc016e0b/kernel_runner.py
- stdout captured 361 bytes, error output went to stderr

## Concepts
- web_search
- TypeError list indexing
- hermes_tools
- API response parsing

## Files
- `/private/tmp/hermes_rkernel_768cfc016e0b/kernel_runner.py`

_Importance: 3 · Confidence: 1_
