---
type: CommandRun
title: Listed kanban workspace directories and contents
description: Inspected /home/davec/.hermes/kanban/workspaces
resource: agentmemory://observation/obs_mxyjxwgn_004869599aae
tags: ["kanban workspaces", "MCP relocation", "MCP repoint", "MCP hosting", "MCP inventory", "task artifacts", "commandrun"]
timestamp: 2026-12-22T10:19:31.607399+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 2
confidence: 1
---
# Summary

The command enumerated the kanban workspace root and top-level contents of each task directory without errors. The workspaces contain prior MCP relocation, repoint, hosting, smoke-test, and inventory artifacts, while t_9055f7da is empty.

## Facts
- Seven task workspace directories were present: t_095f8e94, t_144508f3, t_3acafcc6, t_7af13b2d, t_9055f7da, t_912d0aa4, and t_dd4ebcfb.
- t_095f8e94 contains MCP-RELOCATION-SUMMARY.md.
- t_144508f3 contains check_untouched.py, an MCP config backup tarball, MCP repoint diff/report files, and repoint_mcp.py.
- t_3acafcc6 contains large dst2 summary files, MCP-HOSTING.md, and systemd service unit files.
- t_7af13b2d contains mcp_smoke.py and VERIFY-MCP-REPORT.md.
- t_9055f7da is empty.
- t_912d0aa4 contains mcp-server@.service and pve-mcp-host-prep.md.
- t_dd4ebcfb contains mcp_inventory.py, mcp_manifest.json, and mcp_manifest.md.

## Concepts
- kanban workspaces
- MCP relocation
- MCP repoint
- MCP hosting
- MCP inventory
- task artifacts

## Files
- `/home/davec/.hermes/kanban/workspaces`

_Importance: 2 · Confidence: 1_
