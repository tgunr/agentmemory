---
type: CommandRun
title: yt-dlp version check command failed with exit code 1
description: Terminal command run to locate and check yt-dlp version
resource: agentmemory://observation/obs_mxuxp525_341e7ca82dfa
tags: ["yt-dlp", "terminal command execution", "version check", "commandrun"]
timestamp: 2026-12-19T21:33:32.765844+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to locate yt-dlp and check its version. The binary was found at /home/davec/.local/bin/yt-dlp, but the overall command exited with code 1, meaning the version check failed even though yt-dlp exists on the system.

## Facts
- Tool: terminal, command: command -v yt-dlp youtube-dl; yt-dlp --version 2>/dev/null
- yt-dlp binary found at /home/davec/.local/bin/yt-dlp
- Exit code was 1, indicating command failure
- Duration: 1516 ms
- is_error: true, status: error
- Task ID: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792

## Concepts
- yt-dlp
- terminal command execution
- version check

## Files
- `/home/davec/.local/bin/yt-dlp`

_Importance: 3 · Confidence: 1_
