---
type: Error
title: Terminal command killed by SIGKILL during Hermes app relaunch
description: pgrep-based process kill loop self-terminated the shell
resource: agentmemory://observation/obs_mtd9bw01_f6f93c7fb3e8
tags: ["pgrep self-match", "process management", "SIGKILL", "error"]
timestamp: 2026-08-28T18:00:29.374982+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A relaunch script for the desktop Hermes app killed its own shell process. Because `pgrep -f` matched the full command line (which contained the target path string), `kill -9` terminated the running shell despite the `grep -v $$` guard, so the app was never reopened and no PID was printed.

## Facts
- Command attempted to kill running Hermes processes via `pgrep -f "Hermes.app/Contents/MacOS/Hermes"` then `kill -9`
- Filter `grep -v $$` was intended to exclude the current shell PID
- Command was flagged for "kill process via pgrep/pidof expansion (self-termination)" and auto-approved
- Result exit_code -9 (SIGKILL); no output captured
- The kill loop likely matched the shell's own command line containing the Hermes path string, terminating it before `open -a` ran

## Concepts
- pgrep self-match
- process management
- SIGKILL

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop`

_Importance: 4 · Confidence: 1_
