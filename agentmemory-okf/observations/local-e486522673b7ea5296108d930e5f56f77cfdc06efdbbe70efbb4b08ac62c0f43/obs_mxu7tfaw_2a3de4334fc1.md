---
type: CommandRun
title: Attempted py-spy dump on PID 2581566; py-spy not installed
description: Inspected a Python 3.15.2 process running 6m57s on /home/davec
resource: agentmemory://observation/obs_mxu7tfaw_2a3de4334fc1
tags: ["py-spy profiler", "process inspection", "/proc/PID/exe readlink", "commandrun"]
timestamp: 2026-12-19T09:29:02.648023+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to inspect a long-running Python process (PID 2581566) and attempt a py-spy stack dump. The process is Python 3.15.2 installed via Homebrew Linuxbrew and has been running for nearly 7 minutes, but py-spy is not installed on the system, so profiling could not proceed.

## Facts
- PID 2581566 has run for 06:57 (elapsed time)
- Process executable is /home/linuxbrew/.linuxbrew/Cellar/python@3.15/3.15.2/bin/python3.15
- sudo -n py-spy dump failed with "command not found"
- Command completed with exit code 0 and no error; py-spy availability is the only blocker

## Concepts
- py-spy profiler
- process inspection
- /proc/PID/exe readlink

## Files
- `/proc/2581566/exe`

_Importance: 4 · Confidence: 1_
