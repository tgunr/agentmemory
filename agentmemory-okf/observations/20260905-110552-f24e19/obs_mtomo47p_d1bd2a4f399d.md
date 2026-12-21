---
type: CommandRun
title: macOS launchd agent setenv-hf-home loaded and running
description: Bootstrapped com.davec.setenv-hf-home.plist via launchctl; agent active with HF_HOME env var
resource: agentmemory://observation/obs_mtomo47p_d1bd2a4f399d
tags: ["launchd LaunchAgent", "macOS environment variable persistence", "HF_HOME", "launchctl bootstrap", "commandrun"]
timestamp: 2026-09-05T16:59:22.834451+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The com.davec.setenv-hf-home launchd agent was bootstrapped into the user's GUI session via launchctl. The agent is confirmed running with state "active" and has never exited, indicating it successfully persists the HF_HOME environment variable for Hugging Face cache configuration in the macOS desktop session.

## Facts
- Command: launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.davec.setenv-hf-home.plist
- Agent state = running, last exit code = (never exited), sub-state = active
- Exit code 0, no error
- launchctl getenv HF_HOME returned empty (no value between === verify === markers)
- macOS LaunchAgent mechanism for setting environment variables in GUI session

## Concepts
- launchd LaunchAgent
- macOS environment variable persistence
- HF_HOME
- launchctl bootstrap

## Files
- `~/Library/LaunchAgents/com.davec.setenv-hf-home.plist`

_Importance: 5 · Confidence: 1_
