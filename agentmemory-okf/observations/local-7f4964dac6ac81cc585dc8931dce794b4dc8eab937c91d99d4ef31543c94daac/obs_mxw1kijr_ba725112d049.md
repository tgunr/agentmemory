---
type: CommandRun
title: Listed Hermes kanban workspace and directory contents
description: Terminal ls command on /home/davec/.hermes/kanban paths
resource: agentmemory://observation/obs_mxw1kijr_ba725112d049
tags: ["directory listing", "kanban workspace structure", "commandrun"]
timestamp: 2026-12-20T16:09:41.607652+00:00
source: agentmemory
session_id: local-7f4964dac6ac81cc585dc8931dce794b4dc8eab937c91d99d4ef31543c94daac
importance: 3
confidence: 1
---
# Summary

A terminal command listed the contents of a specific kanban workspace directory and the parent kanban directory. The workspace t_5539956c is empty, while the kanban directory structure includes attachments, boards, logs, workspaces, and a scratch migration directory. The command executed successfully with exit code 0.

## Facts
- Executed: ls -la /home/davec/.hermes/kanban/workspaces/t_5539956c; echo ---; ls -la /home/davec/.hermes/kanban/
- Workspace t_5539956c contains only . and .. entries (empty directory)
- Kanban parent directory contains: attachments, boards, logs, scratch-am-migrate-20261219, workspaces subdirectories and .dispatcher.lock file
- Command completed successfully with exit code 0 and no error

## Concepts
- directory listing
- kanban workspace structure

## Files
- `/home/davec/.hermes/kanban/workspaces/t_5539956c`
- `/home/davec/.hermes/kanban`

_Importance: 3 · Confidence: 1_
