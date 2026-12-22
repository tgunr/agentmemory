---
type: file_write
title: Write locks module for single-flight run lock
description: amazon-access locks.py via write_file hook
resource: agentmemory://observation/obs_mxuejtjt_e84c1b8ee64c
tags: ["fcntl.flock file locking", "single-flight run lock", "context manager", "file_write"]
timestamp: 2026-12-19T12:37:31.865681+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

A locks.py module was written implementing file-based locking for the amazon-access project. It provides an exclusive_lock context manager and a RunLock class that enforces single-flight execution (one ordering run at a time) via advisory fcntl.flock locks, raising BusyError on contention. The write succeeded with lint passing.

## Facts
- Path: /home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/locks.py
- Tool: write_file, bytes_written: 1759, lint status: ok, verified: true
- Defines exclusive_lock context manager using fcntl.flock (LOCK_EX, optional LOCK_NB) on files created 0600
- Defines RunLock class: non-blocking single-flight lock raising BusyError when another run holds the lock
- fcntl.flock is advisory, works on macOS and Linux, held on open file description

## Concepts
- fcntl.flock file locking
- single-flight run lock
- context manager

## Files
- `/home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/locks.py`

_Importance: 5 · Confidence: 1_
