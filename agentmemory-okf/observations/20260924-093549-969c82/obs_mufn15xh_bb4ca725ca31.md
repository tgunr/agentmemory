---
type: CommandRun
title: Launched background `sudo fm license` check
description: License query started silently in a PTY; outcome not yet captured
resource: agentmemory://observation/obs_mufn15xh_bb4ca725ca31
tags: ["background process", "PTY session", "process polling", "license check", "fm license", "sudo", "commandrun"]
timestamp: 2026-09-24T14:39:18.337481+00:00
source: agentmemory
session_id: 20260924_093549_969c82
importance: 3
confidence: 1
---
# Summary

The agent initiated a license query via `sudo fm license` as a background PTY process and the launch itself succeeded (pid 7221). Because notify_on_complete was not set, the command's output was not delivered, so the license result is still unknown until the session is polled or waited on.

## Facts
- Command: `sudo fm license` run with background=true, pty=true, timeout=30
- Background process started successfully: session_id proc_db308032524f, pid 7221, exit_code 0, no error
- System hint: without notify_on_complete=true the process runs silently and no exit notification will arrive
- To get the license output, call process(action='poll') or process(action='wait') on session proc_db308032524f
- Hint notes background=true is best reserved for long-lived processes; one-shot tasks should use notify_on_complete=true

## Concepts
- background process
- PTY session
- process polling
- license check
- fm license
- sudo

_Importance: 3 · Confidence: 1_
