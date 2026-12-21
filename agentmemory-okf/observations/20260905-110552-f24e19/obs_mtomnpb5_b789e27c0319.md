---
type: CommandRun
title: HF_HOME not configured in macOS GUI session
description: Terminal check for Hugging Face cache env var via LaunchAgents and launchctl
resource: agentmemory://observation/obs_mtomnpb5_b789e27c0319
tags: ["macOS launchd", "环境变量", "environment variables", "LaunchAgents", "launchctl", "HF_HOME", "commandrun"]
timestamp: 2026-09-05T16:59:03.517783+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 3
confidence: 1
---
# Summary

A terminal command verified whether the HF_HOME environment variable is configured in the macOS user GUI session. It checked both ~/Library/LaunchAgents/ for relevant plist files and the active launchd GUI domain via launchctl print. Neither source defines HF_HOME, so the Hugging Face cache directory variable is not active in the graphical session context.

## Facts
- Checked ~/Library/LaunchAgents/ for plist files matching env/launchctl/setenv patterns; no matches found
- Ran launchctl print gui/$(id -u) | grep -i HF_HOME; returned no results
- Output confirms: HF_HOME not set in gui session
- Command exit code: 0, no errors
- Timestamp: 2026-09-05T16:59:03.517783+00:00

## Concepts
- macOS launchd
- 环境变量
- environment variables
- LaunchAgents
- launchctl
- HF_HOME

## Files
- `~/Library/LaunchAgents/`

_Importance: 3 · Confidence: 1_
