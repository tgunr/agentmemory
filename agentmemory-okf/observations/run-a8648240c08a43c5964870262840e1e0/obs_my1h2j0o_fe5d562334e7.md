---
type: CommandRun
title: SSH log command failed due to zsh quoting
description: Terminal command over SSH to mini.local
resource: agentmemory://observation/obs_my1h2j0o_fe5d562334e7
tags: ["SSH remote command execution", "zsh shell quoting", "macOS log command", "commandrun"]
timestamp: 2026-12-24T11:22:27.144425+00:00
source: agentmemory
session_id: run_a8648240c08a43c5964870262840e1e0
importance: 4
confidence: 1
---
# Summary

A terminal command was executed over SSH to query macOS logs for the Music process on mini.local. The command failed with "zsh:log:1: too many arguments" because local shell quoting interfered with the remote predicate syntax. Despite the error, the SSH session returned exit code 0.

## Facts
- Command targeted Music process logs via ssh mini.local using log show with a predicate
- Local zsh interpreted quotes before remote execution, causing "zsh:log:1: too many arguments"
- SSH returned exit code 0 despite the remote command failure
- Duration 622ms, task ID run_a8648240c08a43c5964870262840e1e0

## Concepts
- SSH remote command execution
- zsh shell quoting
- macOS log command

_Importance: 4 · Confidence: 1_
