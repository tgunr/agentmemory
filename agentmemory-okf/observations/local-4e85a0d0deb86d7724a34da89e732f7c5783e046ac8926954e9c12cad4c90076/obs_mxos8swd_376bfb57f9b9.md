---
type: Error
title: Terminal rejects foreground command with '&' backgrounding
description: Sampling /tmp/micdev3 with in-shell backgrounding blocked by tool policy
resource: agentmemory://observation/obs_mxos8swd_376bfb57f9b9
tags: ["terminal tool backgrounding policy", "process sampling with macOS sample", "background process management", "工具调用错误", "后台进程", "error"]
timestamp: 2026-12-15T14:14:15.373306+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 2
confidence: 1
---
# Summary

The terminal tool rejected a compound shell command because it used `&` to background /tmp/micdev3 inside a foreground call. The intended diagnostic was to sample the micdev3 binary's CPU/stack profile over 15 seconds and then terminate it. The fix is to re-issue the launch using the tool's background=true parameter (with notify_on_complete=true), then perform `ps`, `sample`, and `kill` checks in follow-up terminal calls without `&`.

## Facts
- Tool: terminal (post_tool_call hook, duration 8ms, status error, exit_code -1)
- Rejected command: `date; /tmp/micdev3 & pid=$!; sleep 15; ps -o pid,stat,%cpu,etime,command -p $pid; sample $pid 2 -mayDie 2>/dev/null | grep -A15 "Call graph" | head -40; kill $pid 2>/dev/null; wait 2>/dev/null` with timeout 60
- Error message: "Foreground command uses '&' backgrounding. Re-send WITHOUT the '&' as terminal(command=\"<cmd>\", background=true) — add notify_on_complete=true for bounded jobs — then run health checks and tests in follow-up terminal calls."
- Intent was to launch /tmp/micdev3 as a background process, capture its PID, wait 15s, inspect status/CPU/elapsed time with `ps`, capture a 2-second macOS `sample` call graph, then kill it
- The tool returned an empty output string; no command executed

## Concepts
- terminal tool backgrounding policy
- process sampling with macOS sample
- background process management
- 工具调用错误
- 后台进程

## Files
- `/tmp/micdev3`

_Importance: 2 · Confidence: 1_
