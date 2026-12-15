---
type: Error
title: Contact access denied
description: mcp__apple_mcp__contacts tool execution failed
resource: agentmemory://observation/obs_mttiih3d_9b46940760ce
tags: ["macOS permissions", "Privacy & Security settings", "system access control", "error"]
timestamp: 2026-09-09T03:01:51.975393+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260908_220010
importance: 3
confidence: 1
---
# Summary

The attempt to retrieve contact information via the Apple MCP tool failed due to insufficient system-level permissions. The user must manually grant the application access to the Contacts app in macOS settings to proceed.

## Facts
- Attempted to find contact named 'manager'
- Access denied by macOS system permissions
- Error requires manual intervention in System Preferences > Security & Privacy > Privacy > Contacts

## Concepts
- macOS permissions
- Privacy & Security settings
- system access control

_Importance: 3 · Confidence: 1_
