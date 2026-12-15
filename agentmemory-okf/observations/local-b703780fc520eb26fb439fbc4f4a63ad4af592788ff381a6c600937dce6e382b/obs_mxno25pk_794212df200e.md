---
type: FileRead
title: Read System Memory Profile
description: Accessing MEMORY.md for user preferences and environment context
resource: agentmemory://observation/obs_mxno25pk_794212df200e
tags: ["non-destructive file creation", "launchctl bootstrap", "SAMBA latency", "MCP reload", "headless macOS", "fileread"]
timestamp: 2026-12-14T19:29:20.744368+00:00
source: agentmemory
session_id: local-b703780fc520eb26fb439fbc4f4a63ad4af592788ff381a6c600937dce6e382b
importance: 8
confidence: 1
---
# Summary

The agent read the core memory profile to understand system constraints, user preferences, and specific operational rules. This includes critical workflow rules like non-destructive CAD editing and technical details regarding SAMBA latency and macOS launchctl usage.

## Facts
- User preference: non-destructive file creation for SCAD/STL (create variants instead of overwriting).
- System architecture: Hermes 2-Mac (GUI) + agent runtime on mini.local (32GB RAM).
- CAD rule: "You should have made a new scad file, I want to keep the old one" is a permanent rule.
- macOS management: Use `launchctl bootstrap user/$(id -u) <plist>` for headless operation.
- Environment: Pro.local mounts 10 SAMBA shares; metadata latency (~30ms) is too slow for skill-scan hot paths.
- Sudo: User 'davec' is in sudoers with no password required.
- MCP: Reload via `/reload-mcp now` in chat; Desktop MCP reads HERMES_HOME/config.yaml.

## Concepts
- non-destructive file creation
- launchctl bootstrap
- SAMBA latency
- MCP reload
- headless macOS

## Files
- `/Users/davec/.hermes/profiles/free/memories/MEMORY.md`

_Importance: 8 · Confidence: 1_
