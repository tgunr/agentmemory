---
type: Error
title: Terminal tool rejected invalid notify parameter type
description: post_tool_call hook attempted to run nightly index script
resource: agentmemory://observation/obs_mtj5yjk2_7cf1a97292f3
tags: ["terminal tool parameter validation", "notify parameter type error", "boolean vs string parameter", "error"]
timestamp: 2026-09-01T21:12:44.924396+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

The terminal tool was invoked via a post_tool_call hook to run a nightly indexing script in the background, but the call failed immediately because the "notify" field was provided as the string "True" instead of a boolean true or a list of strings. The tool's parameter validation rejected the input before any command execution occurred.

## Facts
- Tool: terminal
- Command: bash ~/.hermes/scripts/nightly_okf_index.sh; echo "SCRIPT_EXIT=$?"
- notify parameter was "True" (string), which is invalid
- Error message: notify must be true/false (notify on exit) or a list of strings (notify on output pattern match)
- background was set to true
- Command did not execute due to parameter validation failure

## Concepts
- terminal tool parameter validation
- notify parameter type error
- boolean vs string parameter

## Files
- `~/.hermes/scripts/nightly_okf_index.sh`

_Importance: 3 · Confidence: 1_
