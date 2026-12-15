---
type: CommandRun
title: List workspace and temporary directories
description: Directory listing via terminal
resource: agentmemory://observation/obs_mxomsk9g_b0e652f9cc08
tags: ["file system structure", "PHP web files", "directory listing", "commandrun"]
timestamp: 2026-12-15T11:41:39.604365+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 2
confidence: 1
---
# Summary

The user executed an 'ls -la' command to inspect the contents of the current workspace and a temporary directory. This reveals that the project files are located in /tmp/cc-admin-work rather than the main workspace directory.

## Facts
- Workspace directory /Users/davec/.hermes/kanban/workspaces/t_40e732e3 is empty.
- /tmp/cc-admin-work contains several web files: aboutus.html, contact.php, designs-index.php, index.php, and signs.html.
- The files in /tmp/cc-admin-work are owned by user 'davec' and group 'wheel'.

## Concepts
- file system structure
- PHP web files
- directory listing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_40e732e3`
- `/tmp/cc-admin-work/aboutus.html`
- `/tmp/cc-admin-work/contact.php`
- `/tmp/cc-admin-work/designs-index.php`
- `/tmp/cc-admin-work/index.php`
- `/tmp/cc-admin-work/signs.html`

_Importance: 2 · Confidence: 1_
