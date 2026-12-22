---
type: CommandRun
title: Listed ~/.config/hermes and ~/.hermes directories and printed date
description: Post-tool-call observation of terminal command execution
resource: agentmemory://observation/obs_mxxvqaam_f6baf79127bf
tags: ["shell command execution", "directory listing", "configuration directory inspection", "commandrun"]
timestamp: 2026-12-21T23:01:45.502145+00:00
source: agentmemory
session_id: local-a7f2ae7558e683e24662e032dfedd4a2285a75ea92e0e3fd3e6df755d83ac457
importance: 3
confidence: 1
---
# Summary

A terminal command listed the first entries of ~/.config/hermes and ~/.hermes, then printed the current date. The command completed successfully with exit code 0 in 146 ms, revealing configuration and data directories used by the Hermes application. This observation captures environment state for a cron-scheduled task.

## Facts
- Command: ls ~/.config/hermes 2>/dev/null | head; ls ~/.hermes 2>/dev/null | head -20; date
- Tool name: terminal; tool call ID: call_88562e96a6a9
- Exit code: 0; duration: 146 ms; no error
- Task ID: cron:579965e2d62f:130e2d402e9747f18101f12fa91f6221
- Combined output includes auth.json, auth.lock, backend_migration, browser_cl_results.json, browser_gpu_results.json, channel_directory.json, check_msgs.sh, cl_4090.json, and other entries
- Combined output also includes agentmemory_observer_debug.log, amazon-access, assets, attachments, audio_cache, backups, bin, bootstrap-cache, bot-desktop, bot_relay, cache, checkpoints
- System date printed: Mon Dec 21 05:01:45 PM CST 2026

## Concepts
- shell command execution
- directory listing
- configuration directory inspection

## Files
- `~/.config/hermes`
- `~/.hermes`

_Importance: 3 · Confidence: 1_
