---
type: Error
title: Command Blocked: Dangerous launchctl operation
description: Attempted to manage launchd services via SSH
resource: agentmemory://observation/obs_mxqg2i2d_c1d1390fc6bb
tags: ["launchd", "LaunchAgents", "launchctl", "security policy blocking", "remote service deployment", "error"]
timestamp: 2026-12-16T18:08:58.357277+00:00
source: agentmemory
session_id: local-15c7390e6c32361333b0c5ec226ae974ca4f7a8bdd74374835b4d7debf1ce99a
importance: 7
confidence: 1
---
# Summary

The agent attempted to deploy and start a persistent background service on a remote machine using launchctl. The security engine blocked the command as it is flagged as dangerous because it has the potential to stop or restart the hermes launchd service, which would terminate active agents.

## Facts
- The command attempted to create a LaunchAgent (com.davec.reveal-in-finder.plist) and manage it using launchctl bootout/bootstrap/kickstart.
- The operation was blocked by the security policy because it involves restarting services that could kill running agents.
- The error message suggests setting 'approvals.single_query_mode: approve' in config.yaml to bypass this, but advises finding an alternative approach.
- The target host is davec@192.168.88.128.

## Concepts
- launchd
- LaunchAgents
- launchctl
- security policy blocking
- remote service deployment

## Files
- `/tmp/hermes-verify-reveal/work/reveal_in_finder_fixed.py`

_Importance: 7 · Confidence: 1_
