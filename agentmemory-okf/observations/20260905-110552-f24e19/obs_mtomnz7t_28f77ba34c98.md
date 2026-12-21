---
type: file_write
title: Write LaunchAgent plist for HF_HOME env var
description: macOS LaunchAgent sets HF_HOME to /Volumes/AI/cache/huggingface
resource: agentmemory://observation/obs_mtomnz7t_28f77ba34c98
tags: ["macOS LaunchAgent", "environment variable", "HF_HOME", "launchctl", "plist", "file_write"]
timestamp: 2026-09-05T16:59:16.352407+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

Wrote a macOS Launch Agent property list that sets the HF_HOME environment variable to /Volumes/AI/cache/huggingface using launchctl setenv at load time. This configures the Hugging Face cache directory location for the user session. The file was written successfully and verified, with parent directories created as needed.

## Facts
- Wrote com.davec.setenv-hf-home.plist to /Users/davec/Library/LaunchAgents/
- Plist uses launchctl setenv to set HF_HOME=/Volumes/AI/cache/huggingface
- RunAtLoad is true, so variable is set on user login
- File is 508 bytes, verified after write, directories were created
- Lint skipped: no linter available for .plist files

## Concepts
- macOS LaunchAgent
- environment variable
- HF_HOME
- launchctl
- plist

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.setenv-hf-home.plist`

_Importance: 5 · Confidence: 1_
