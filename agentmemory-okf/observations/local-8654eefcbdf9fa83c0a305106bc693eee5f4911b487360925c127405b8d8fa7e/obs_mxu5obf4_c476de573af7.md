---
type: Error
title: Agentmemory config search command timed out
description: Terminal command searching Hermes Desktop app config directories exceeded 120s timeout
resource: agentmemory://observation/obs_mxu5obf4_c476de573af7
tags: ["terminal command timeout", "agentmemory configuration search", "Hermes Desktop app", "error"]
timestamp: 2026-12-19T08:29:05.104066+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 3
confidence: 1
---
# Summary

A terminal command designed to locate agentmemory configuration across Hermes Desktop app directories timed out after 120 seconds (exit code 124). The Hermes Desktop app did not respond, preventing the search from completing. The hint recommends increasing the timeout up to 600s or running the command in the background.

## Facts
- Command searched ~/.hermes, ~/.agentmemory/.env, and ~/Library/LaunchAgents for agentmemory references including port 3111 and AGENTMEMORY_URL
- Command timed out after 120 seconds with exit code 124
- Error message states "the Hermes Desktop app did not answer" and "Command timed out after 120s"
- Hint suggests raising timeout (foreground max 600s) or using background=true with notify_on_complete=true
- Task ID: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
- Tool call ID: call_f1faac7aec9633c309055c61

## Concepts
- terminal command timeout
- agentmemory configuration search
- Hermes Desktop app

## Files
- `~/.hermes`
- `~/.agentmemory/.env`
- `~/Library/LaunchAgents`

_Importance: 3 · Confidence: 1_
