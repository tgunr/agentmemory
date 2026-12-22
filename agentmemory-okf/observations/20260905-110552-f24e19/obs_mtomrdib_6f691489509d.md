---
type: CommandRun
title: Configured HF_TOKEN and HF_HOME via launchctl on macOS
description: post_tool_call hook, terminal command, exit code 0
resource: agentmemory://observation/obs_mtomrdib_6f691489509d
tags: ["launchctl", "macOS LaunchAgents", "environment variables", "HF_TOKEN", "HF_HOME", "commandrun"]
timestamp: 2026-09-05T17:01:54.845541+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The terminal command replaced an outdated macOS LaunchAgent with a new one (com.davec.setenv-hf), then immediately set the HF_TOKEN environment variable for the GUI session by reading a token file from /Volumes/AI/cache/huggingface/token. Verification confirmed HF_HOME is /Volumes/AI/cache/huggingface and HF_TOKEN is present in the GUI environment. This ensures Hugging Face libraries can authenticate and locate the cache directory without manual intervention in new sessions.

## Facts
- Unloaded old launch agent com.davec.setenv-hf-home via launchctl bootout
- Removed ~/Library/LaunchAgents/com.davec.setenv-hf-home.plist
- Bootstrapped new launch agent com.davec.setenv-hf via launchctl bootstrap gui/$(id -u)
- Read HF token from /Volumes/AI/cache/huggingface/token, stripped whitespace
- Set HF_TOKEN environment variable via launchctl setenv
- Verified GUI env: HF_HOME=/Volumes/AI/cache/huggingface, HF_TOKEN set (redacted)
- Command completed with exit code 0 and no errors

## Concepts
- launchctl
- macOS LaunchAgents
- environment variables
- HF_TOKEN
- HF_HOME

## Files
- `/Volumes/AI/cache/huggingface/token`
- `~/Library/LaunchAgents/com.davec.setenv-hf-home.plist`
- `~/Library/LaunchAgents/com.davec.setenv-hf.plist`

_Importance: 5 · Confidence: 1_
