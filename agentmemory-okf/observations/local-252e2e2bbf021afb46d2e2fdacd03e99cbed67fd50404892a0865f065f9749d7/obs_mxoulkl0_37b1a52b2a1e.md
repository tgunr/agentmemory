---
type: file_edit
title: Update PHP server command in walkthrough.sh
description: Adding -t flag for site designation
resource: agentmemory://observation/obs_mxoulkl0_37b1a52b2a1e
tags: ["PHP CLI", "shell scripting", "development server configuration", "file_edit"]
timestamp: 2026-12-15T15:20:10.356706+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

The shell script `walkthrough.sh` was updated to pass the site identifier using the -t flag when starting the PHP development server. This change ensures the router is aware of the specific site context.

## Facts
- Modified the PHP CLI command to include the -t "$SITE" argument
- The command runs a router.php server with custom sendmail and session paths
- Output is redirected to $S/server.log

## Concepts
- PHP CLI
- shell scripting
- development server configuration

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5/walkthrough.sh`

_Importance: 5 · Confidence: 1_
