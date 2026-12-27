---
type: FileRead
title: agentmemory plugin.yaml manifest read
description: Reading the agentmemory plugin manifest at develop profile path
resource: agentmemory://observation/obs_mxvxfd29_481a9cb89b4e
tags: ["Hermes plugin", "plugin.yaml manifest", "agentmemory", "environment variables", "fileread"]
timestamp: 2026-12-20T14:13:42.751487+00:00
source: agentmemory
session_id: local-f1484e4e69f42615b377d9632608586344f823a64941a45a06103f97ddb02e14
importance: 3
confidence: 1
---
# Summary

The agent read the plugin.yaml manifest for the agentmemory Hermes plugin, which configures a persistent memory system with profile-scoped capture and recall. The plugin requires Hermes version >=0.21.6 and defines four optional environment variables including a password-protected authentication secret. No hooks are currently provided by this plugin version.

## Facts
- Plugin name: agentmemory, version 0.9.36
- Description: Persistent memory for Hermes Agent with profile-scoped capture, recall, and native memory tools
- Author: Rohit Ghumare; homepage: https://github.com/rohitg00/agentmemory
- Optional env vars: AGENTMEMORY_URL, AGENTMEMORY_SECRET (password-protected), AGENTMEMORY_PROJECT_NAME, AGENTMEMORY_AGENT_ID
- Requires Hermes >=0.21.6
- Provides empty hook list ([]); no hooks registered
- File: 20 lines, 750 bytes, not truncated

## Concepts
- Hermes plugin
- plugin.yaml manifest
- agentmemory
- environment variables

## Files
- `/Users/davec/.hermes/profiles/develop/plugins/agentmemory/plugin.yaml`

_Importance: 3 · Confidence: 1_
