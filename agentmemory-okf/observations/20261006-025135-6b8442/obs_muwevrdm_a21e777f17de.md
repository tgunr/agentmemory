---
type: file_edit
title: Blocked patch to Hermes config.yaml
description: post_tool_call hook for patch tool
resource: agentmemory://observation/obs_muwevrdm_a21e777f17de
tags: ["configuration file protection", "Hermes config", "patch refused", "file_edit"]
timestamp: 2026-10-06T08:23:14.261439+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The agent tried to patch ~/.hermes/config.yaml to register a new audit-context exec command, but the system blocked the write because it is a security-sensitive configuration file. The agent was told to edit the file directly or use the hermes config command instead.

## Facts
- Patch attempted to add audit-context command block to /Users/davec/.hermes/config.yaml
- Operation refused: file is security-sensitive configuration
- System instructs user to edit ~/.hermes/config.yaml directly or use 'hermes config' CLI
- Patch would have inserted audit-context above existing classify command

## Concepts
- configuration file protection
- Hermes config
- patch refused

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
