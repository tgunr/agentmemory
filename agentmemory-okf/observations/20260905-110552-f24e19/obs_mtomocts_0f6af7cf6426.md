---
type: CommandRun
title: Set HF_HOME environment variable via launchctl
description: Configure HuggingFace cache to external AI volume
resource: agentmemory://observation/obs_mtomocts_0f6af7cf6426
tags: ["environment variable configuration", "HuggingFace cache", "launchctl", "macOS environment management", "commandrun"]
timestamp: 2026-09-05T16:59:33.995276+00:00
source: agentmemory
session_id: 20260905_110552_f24e19
importance: 5
confidence: 1
---
# Summary

The agent configured the HF_HOME environment variable to direct HuggingFace's cache directory to an external volume at /Volumes/AI/cache/huggingface. The launchctl setenv command executed successfully (exit code 0), and the subsequent launchctl getenv call verified the value is correctly set for the session.

## Facts
- Command: launchctl setenv HF_HOME /Volumes/AI/cache/huggingface
- setexit=0 confirms launchctl setenv succeeded
- launchctl getenv HF_HOME returned /Volumes/AI/cache/huggingface
- Exit code 0, error null

## Concepts
- environment variable configuration
- HuggingFace cache
- launchctl
- macOS environment management

## Files
- `/Volumes/AI/cache/huggingface`

_Importance: 5 · Confidence: 1_
