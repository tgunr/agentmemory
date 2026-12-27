---
type: FileRead
title: Read worker lifecycle functions in kanban_db_dispatch.py
description: Lines 375-434 of 3077, covering worker alive checks, PID recycling detection, and signal polling
resource: agentmemory://observation/obs_muqjgn89_772f7f9caa31
tags: ["PID recycling detection", "プロセスフィンガープリント検証", "worker process lifecycle", "SIGKILL signaling", "fileread"]
timestamp: 2026-10-02T05:44:50.070440+00:00
source: agentmemory
session_id: 20261002_004400_0ab9d9
importance: 5
confidence: 1
---
# Summary

Read the middle section of kanban_db_dispatch.py containing worker process management logic. The code implements fingerprint-based verification to prevent signaling stranger processes after PID reuse, with separate handling for legacy rows (no fingerprint), UNVERIFIED spawns, and normal spawns. Functions support checking worker liveness, detecting PID recycling, sending signals, and polling for worker exit.

## Facts
- File: /Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py
- File size: 139543 bytes, total lines: 3077
- _worker_alive returns True when pid is live and matches its spawn fingerprint; UNVERIFIED fingerprint keeps existence answer but _terminate_reclaimed_worker refuses to signal it
- _pid_recycled returns True when a live pid is NOT the fingerprinted process; str fingerprints with "|" compare via _process_fingerprint, integer fingerprints compare start time via _start_times_agree
- _kill_fn returns the provided signal_fn test hook, else os.kill if available
- _poll_worker_exit polls ~5 seconds (10 x 0.5 s) for pid to die using _worker_alive
- _sigkill is a best-effort SIGKILL returning whether signal was delivered

## Concepts
- PID recycling detection
- プロセスフィンガープリント検証
- worker process lifecycle
- SIGKILL signaling

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/kanban_db_dispatch.py`

_Importance: 5 · Confidence: 1_
