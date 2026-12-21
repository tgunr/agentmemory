---
type: Search
title: TERMINAL_CWD environment variable usage across Python files
description: Searched hermes-agent for os.environ["TERMINAL_CWD"] pattern; found 188 matches, truncated
resource: agentmemory://observation/obs_mtk30dks_dd60495286fa
tags: ["TERMINAL_CWD environment variable", "process-global cwd override", "readers-writer lock", "cron job workdir serialization", "search"]
timestamp: 2026-09-02T12:37:57.818531+00:00
source: agentmemory
session_id: 20260902_073357_20517b
importance: 5
confidence: 1
---
# Summary

A file search across the hermes-agent Python codebase found 188 references to the TERMINAL_CWD environment variable, with results truncated. The variable is used as a process-global override for the working directory, retargeting terminal and code-exec tools in cli.py, and is guarded by a readers-writer lock in cron/scheduler.py to coordinate concurrent cron jobs that mutate or observe it.

## Facts
- Search path: /Users/davec/.hermes/hermes-agent/*.py
- Total match count: 188 (results truncated)
- Pattern matched: os.environ["TERMINAL_CWD"] | environ['TERMINAL_CWD' | setdefault('TERMINAL_CWD
- cli.py line 8701: os.environ["TERMINAL_CWD"] = recorded (retargets terminal/code-exec tools to process cwd)
- cli.py line 21294: os.environ["TERMINAL_CWD"] = info["path"] (worktree info path)
- cron/scheduler.py uses _ReadWriteLock (writer-preferring readers-writer lock) to serialize access to process-global TERMINAL_CWD
- cron/scheduler.py line 5879: os.environ["TERMINAL_CWD"] = _job_workdir (workdir job writer)
- cron/scheduler.py lines 6758-6762: restores prior TERMINAL_CWD or pops it after job completes

## Concepts
- TERMINAL_CWD environment variable
- process-global cwd override
- readers-writer lock
- cron job workdir serialization

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`

_Importance: 5 · Confidence: 1_
