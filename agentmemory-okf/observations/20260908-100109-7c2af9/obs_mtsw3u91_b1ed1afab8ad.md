---
type: CommandRun
title: Run hermes profile show in background
description: Executing profiling command via terminal
resource: agentmemory://observation/obs_mtsw3u91_b1ed1afab8ad
tags: ["profiling", "background process", "hermes", "commandrun"]
timestamp: 2026-09-08T16:34:37.665604+00:00
source: agentmemory
session_id: 20260908_100109_7c2af9
importance: 3
confidence: 1
---
# Summary

The user initiated a Hermes profiling command in the background. Since notify_on_complete was not set, the process will run silently, requiring manual polling or waiting to check for completion.

## Facts
- Command executed: hermes profile show
- Process running in background with PID 51389
- Session ID: proc_00d0c955e9fa
- Process is running silently without completion notification

## Concepts
- profiling
- background process
- hermes

_Importance: 3 · Confidence: 1_
