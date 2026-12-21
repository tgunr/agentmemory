---
type: Search
title: Search found agentmemory-tunnel LaunchAgent matching '3111'
description: grep for '3111' in LaunchAgents and Hermes cron jobs
resource: agentmemory://observation/obs_mxvy6piv_30ba938c0c3e
tags: ["LaunchAgent", "plist", "cron job", "agentmemory", "port 3111", "search"]
timestamp: 2026-12-20T14:34:58.615163+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 5
confidence: 1
---
# Summary

A code execution searched the user's LaunchAgent plist files and Hermes cron jobs for references to '3111'. It discovered com.davec.agentmemory-tunnel.plist containing the match, while no cron jobs matched. This identifies a persistent LaunchAgent configuration tied to the agentmemory tunnel on port 3111.

## Facts
- grep -l '3111' ~/Library/LaunchAgents/*.plist returned /Users/davec/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist
- /Users/davec/.hermes/cron/jobs.json was scanned; no jobs matched '3111' or 'agentmemory'
- Command exit code 0; captured stdout was 73 bytes
- Tool: execute_code via hermes_tools terminal, session mode, execution_count 94

## Concepts
- LaunchAgent
- plist
- cron job
- agentmemory
- port 3111

## Files
- `/Users/davec/Library/LaunchAgents/com.davec.agentmemory-tunnel.plist`
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 5 · Confidence: 1_
