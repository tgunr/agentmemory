---
type: file_write
title: Created macOS LaunchAgent plist for HuggingFace environment variables
description: post_tool_call hook observed write_file to /Users/davec/Library/LaunchAgents/com.davec.setenv-hf.plist
resource: agentmemory://observation/obs_mtomr6w4_d5af615bfc89
tags: ["LaunchAgent", "launchd", "macOS environment variables", "plist configuration", "file_write"]
timestamp: 2026-09-05T17:01:46.268522+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 4
confidence: 1
---
# Summary

A LaunchAgent property list was written to configure macOS launchd to set HF_HOME and HF_TOKEN environment variables at load. The HF_TOKEN is read from a token file under /Volumes/AI/cache/huggingface. This ensures HuggingFace CLI and libraries pick up the correct cache directory and authentication token system-wide.

## Facts
- Wrote a LaunchAgent plist (566 bytes) at /Users/davec/Library/LaunchAgents/com.davec.setenv-hf.plist
- Plist label: com.davec.setenv-hf, RunAtLoad: true
- Program runs /bin/sh -c to set HF_HOME=/Volumes/AI/cache/huggingface and HF_TOKEN from /Volumes/AI/cache/huggingface/token via launchctl setenv
- Result verified: true, dirs_created: true, lint skipped (no linter for .plist)

## Concepts
- LaunchAgent
- launchd
- macOS environment variables
- plist configuration

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.setenv-hf.plist`

_Importance: 4 · Confidence: 1_
