---
type: FileRead
title: Read Hermes config.yaml editing reference guide
description: Reference doc for programmatically editing ~/.hermes/config.yaml
resource: agentmemory://observation/obs_mtbeohlw_3c52290d1a90
tags: ["Hermes config.yaml editing", "hermes config set CLI", "profile-specific configuration", "MCP servers configuration", "fileread"]
timestamp: 2026-08-27T10:54:42.964692+00:00
source: agentmemory
session_id: 20260827_054258_2196fc
importance: 4
confidence: 1
---
# Summary

Read a reference guide covering recipes for editing ~/.hermes/config.yaml programmatically. The document explains CLI guards, scalar setting via hermes config set, Python-based handling of slash keys, MCP server configuration, and quick_commands reconciliation across profiles.

## Facts
- patch and write_file tools refuse config.yaml edits; security-sensitive configuration must be edited directly or via 'hermes config'
- Use `hermes config set` for scalar values; use terminal Python one-liners for slash keys, deep maps, and list-of-maps under slash IDs
- `hermes config set` mangles `/` inside dict keys; Python regex/YAML parsing is the reliable workaround
- MCP servers now live in config.yaml under mcp_servers; the old MCP Router is retired
- Config changes take effect on /reset (new session) or gateway restart, not mid-conversation
- quick_commands are profile-specific; Hermes reads the active profile's config.yaml, so missing commands must be added to the file the chat reads

## Concepts
- Hermes config.yaml editing
- hermes config set CLI
- profile-specific configuration
- MCP servers configuration

## Files
- `/Users/davec/.hermes/skills/configuration/hermes-config-layering/references/editing-config-yaml.md`

_Importance: 4 · Confidence: 1_
