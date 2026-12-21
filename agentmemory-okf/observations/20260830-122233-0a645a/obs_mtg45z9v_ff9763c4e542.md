---
type: CommandRun
title: Background SSH download of llama.cpp master archive on pve.local
description: Terminal command executed remotely via SSH, flagged for recursive delete and auto-approved
resource: agentmemory://observation/obs_mtg45z9v_ff9763c4e542
tags: ["SSH remote execution", "rm -rf recursive delete", "GitHub archive download", "background process", "llama.cpp", "commandrun"]
timestamp: 2026-08-30T17:59:14.127398+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 5
confidence: 1
---
# Summary

A background SSH command was launched on pve.local to wipe an existing llama.cpp directory and fetch the latest master branch tarball from GitHub into /tmp, with progress logged to /tmp/fetch.log. The operation was auto-approved despite the recursive delete risk. Process tracking details and a "DONE:" watch pattern were provided for monitoring completion.

## Facts
- Executed SSH command on pve.local to remove ~/llama.cpp recursively and download https://github.com/ggml-org/llama.cpp/archive/refs/heads/master.tar.gz using python3 fetch_parallel.py
- Archive saved to /tmp/llamacpp.tar.gz, output logged to /tmp/fetch.log via tee
- Background process started: PID 27989, session ID proc_d4a4a3abe9da, exit code 0
- Command was flagged for recursive delete (rm -rf) and auto-approved by smart approval
- Watch pattern set to "DONE:" for completion notification

## Concepts
- SSH remote execution
- rm -rf recursive delete
- GitHub archive download
- background process
- llama.cpp

## Files
- `/tmp/llamacpp.tar.gz`
- `/tmp/fetch.log`
- `~/llama.cpp`

_Importance: 5 · Confidence: 1_
