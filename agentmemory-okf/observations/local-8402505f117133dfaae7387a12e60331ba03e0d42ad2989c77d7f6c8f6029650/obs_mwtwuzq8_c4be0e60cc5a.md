---
type: CommandRun
title: Terminal command rejected for inline backgrounding with ampersand
description: post_tool_call hook, terminal tool error
resource: agentmemory://observation/obs_mwtwuzq8_c4be0e60cc5a
tags: ["terminal command execution", "background process handling", "commandrun"]
timestamp: 2026-11-23T23:42:37.664383+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 4
confidence: 1
---
# Summary

A terminal command was rejected because it used the '&' shell operator to background a process directly in the command string. The system requires background jobs to be submitted via the background=true parameter instead, with health checks and tests run in follow-up calls. The blocked command intended to execute a Python recovery script and capture output to a log file.

## Facts
- Command attempted to background process using '&' inline in a foreground terminal call
- System returned exit_code -1, status error, is_error true after 404ms
- Required pattern: remove '&' and use terminal(command="...", background=true) with optional notify_on_complete=true
- Target script was /tmp/recover_all_sessions.py, redirecting output to /tmp/recover_all_v2.log

## Concepts
- terminal command execution
- background process handling

## Files
- `/tmp/recover_all_sessions.py`
- `/tmp/recover_all_v2.log`

_Importance: 4 · Confidence: 1_
