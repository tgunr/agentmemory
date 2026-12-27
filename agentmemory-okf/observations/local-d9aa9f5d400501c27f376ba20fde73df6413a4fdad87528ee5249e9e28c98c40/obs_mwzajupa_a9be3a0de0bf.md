---
type: CommandRun
title: Terminal command failed due to background & operator
description: macOS pbs/launchservices command rejected for using '&' in foreground
resource: agentmemory://observation/obs_mwzajupa_a9be3a0de0bf
tags: ["terminal background execution", "macOS launch services", "command backgrounding operator", "commandrun"]
timestamp: 2026-11-27T18:04:43.438050+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

A macOS terminal command to restart pbs and flush the launch services database was rejected because it used the '&' backgrounding operator in a foreground terminal call. The system requires background jobs to be submitted via terminal(command="<cmd>", background=true) with optional notify_on_complete=true, rather than shell-level '&' backgrounding.

## Facts
- Tool: terminal; command attempted to restart pbs and flush macOS launch services database via lsregister
- Command included `lsregister -kill -r -domain local -domain system -domain user &` with backgrounding operator '&'
- Error: Foreground command uses '&' backgrounding; must use terminal(command="<cmd>", background=true) instead
- Suggested fix: add notify_on_complete=true for bounded jobs, run health checks/tests in follow-up terminal calls
- Duration: 405ms, exit code: -1, status: error, task_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

## Concepts
- terminal background execution
- macOS launch services
- command backgrounding operator

_Importance: 4 · Confidence: 1_
