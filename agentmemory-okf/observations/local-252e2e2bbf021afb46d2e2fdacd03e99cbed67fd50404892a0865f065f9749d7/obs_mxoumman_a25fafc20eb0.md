---
type: CommandRun
title: Search for CC_AUTH_DATA_DIR in README
description: Copied README from site directory and grepped for auth data directory variable
resource: agentmemory://observation/obs_mxoumman_a25fafc20eb0
tags: ["environment variables", "security best practices", "webroot isolation", "CC_AUTH_DATA_DIR", "commandrun"]
timestamp: 2026-12-15T15:20:59.231978+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The agent copied the project README to the local workspace and searched for the configuration variable CC_AUTH_DATA_DIR. This helps identify the storage location for authentication data, noting it is kept outside the webroot for security.

## Facts
- Copied /Volumes/alpha/sites/cc-admin/README.md to workspace
- Found CC_AUTH_DATA_DIR at line 141
- Context indicates CC_AUTH_DATA_DIR is located next to credentials and outside the webroot

## Concepts
- environment variables
- security best practices
- webroot isolation
- CC_AUTH_DATA_DIR

## Files
- `/Volumes/alpha/sites/cc-admin/README.md`
- `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5/README.md`

_Importance: 4 · Confidence: 1_
