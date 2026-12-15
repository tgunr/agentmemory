---
type: CommandRun
title: Environment Discovery: Home Directory and Disk Snapshots
description: Exploring user directory structure and APFS snapshots
resource: agentmemory://observation/obs_mxohnwkm_1471e63b0f12
tags: ["APFS snapshots", "directory structure", "Time Machine", "macOS environment", "commandrun"]
timestamp: 2026-12-15T09:18:04.198217+00:00
source: agentmemory
session_id: local-53ba8f631e7993a6608042dbaaf54b81784c0ef897ae9637ba3f66aabf20116f
importance: 2
confidence: 1
---
# Summary

The agent executed a series of diagnostic commands to map the user's home directory and check for local APFS snapshots. This provides context on the available workspace and system recovery points.

## Facts
- ~/AI-Prompt-Vault does not exist.
- Home directory contains 88 visible files/folders and 390 total files including hidden ones.
- Significant directories include: AI, MCP, MCP_Local, projects, workspace, and hermes-webui.
- Multiple Time Machine local snapshots exist on the root disk from 2026-12-14.

## Concepts
- APFS snapshots
- directory structure
- Time Machine
- macOS environment

## Files
- `~/AGENTS.md`
- `~/MCP_ROUTER.md`
- `~/hermes-webui`

_Importance: 2 · Confidence: 1_
