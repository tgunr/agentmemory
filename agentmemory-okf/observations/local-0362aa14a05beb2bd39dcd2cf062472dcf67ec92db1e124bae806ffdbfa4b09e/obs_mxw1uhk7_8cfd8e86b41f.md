---
type: CommandRun
title: Listed Hermes kanban workspace and attachments directories
description: Terminal command executed with exit code 0
resource: agentmemory://observation/obs_mxw1uhk7_8cfd8e86b41f
tags: ["terminal command", "directory listing", "configuration files", "kanban attachments", "commandrun"]
timestamp: 2026-12-20T16:17:26.887748+00:00
source: agentmemory
session_id: local-0362aa14a05beb2bd39dcd2cf062472dcf67ec92db1e124bae806ffdbfa4b09e
importance: 2
confidence: 1
---
# Summary

A terminal command listed two directories under the Hermes kanban data path. The workspace directory appears empty except for standard entries, while the attachments directory holds several configuration files including YAML, Python, Markdown, and a tarball, suggesting config layer artifacts.

## Facts
- Command: ls -la /home/davec/.hermes/kanban/workspaces/t_c9a13b5c; ls -la /home/davec/.hermes/kanban/attachments/t_5539956c/
- Workspace directory /home/davec/.hermes/kanban/workspaces/t_c9a13b5c contains only . and .. entries
- Attachments directory /home/davec/.hermes/kanban/attachments/t_5539956c/ contains config.example.yaml, CONFIG.md, config.py, opportunity-scanner-config-layer-0.1.0.tar.gz, and test_config.py
- Exit code was 0 with no error

## Concepts
- terminal command
- directory listing
- configuration files
- kanban attachments

## Files
- `/home/davec/.hermes/kanban/workspaces/t_c9a13b5c`
- `/home/davec/.hermes/kanban/attachments/t_5539956c`

_Importance: 2 · Confidence: 1_
