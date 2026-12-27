---
type: CommandRun
title: Process 46922 listening on localhost:57206
description: Terminal inspection of process sockets and cmdline
resource: agentmemory://observation/obs_mt38lrvm_a095d15a026e
tags: ["lsof", "process port inspection", "/proc filesystem", "listening socket", "commandrun"]
timestamp: 2026-08-21T17:42:29.215820+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 3
confidence: 1
---
# Summary

A terminal command inspected process 46922 to identify its listening socket and command line. lsof showed it listening on localhost port 57206, while /proc/46922/cmdline produced no readable output, suggesting the process may have exited or its cmdline is inaccessible.

## Facts
- lsof -p 46922 revealed the process is listening on localhost:57206
- cat /proc/46922/cmdline returned no visible output after the --- separator
- Command exit code was 0 with no errors

## Concepts
- lsof
- process port inspection
- /proc filesystem
- listening socket

## Files
- `/proc/46922/cmdline`

_Importance: 3 · Confidence: 1_
