---
type: CommandRun
title: Started background macOS build (npm run dist:mac)
description: Background terminal process in ~/.hermes/hermes-agent/apps/desktop
resource: agentmemory://observation/obs_mwjchdb5_2472dc377384
tags: ["npm dist:mac build script", "macOS desktop app packaging", "background terminal process", "shell command approval", "commandrun"]
timestamp: 2026-11-16T14:14:27.994542+00:00
source: agentmemory
session_id: local-d8990a682912bc769e4607cb9d9345167e788d3b6f7b6fe407e0640a823d637a
importance: 3
confidence: 1
---
# Summary

A background build of the macOS desktop application was launched from the hermes-agent desktop app directory. The process started successfully with exit code 0, but the real build outcome is pending because output was piped through tail -60 and the notification arrives on completion.

## Facts
- Command: cd ~/.hermes/hermes-agent/apps/desktop && zsh -lic 'npm run dist:mac' 2>&1 | tail -60
- Process ran in background with session_id proc_9fe35adee7ce and pid 45395
- Submission exit_code was 0; output was truncated by tail -60 and actual build result not yet shown
- Command was auto-approved via a previously saved 'always' approval for shell commands using -c/-lc flags
- notify_on_complete is true, so a notification will fire when the build finishes

## Concepts
- npm dist:mac build script
- macOS desktop app packaging
- background terminal process
- shell command approval

## Files
- `~/.hermes/hermes-agent/apps/desktop`

_Importance: 3 · Confidence: 1_
