---
type: CommandRun
title: Compared hermes config.yaml files and inspected MCP process tree
description: Terminal diagnostic of config file identity and desktop-spawned MCP servers
resource: agentmemory://observation/obs_mtf3nost_15373ae0307c
tags: ["MCP servers", "hermes config", "process tree", "YAML configuration", "enabled servers", "commandrun"]
timestamp: 2026-08-30T00:57:14.569180+00:00
source: agentmemory
session_id: 20260829_191803_7233ac
importance: 5
confidence: 1
---
# Summary

A terminal command compared the root config.yaml with profiles/default/config.yaml and listed running MCP server processes. The two config files are distinct (different inodes and sizes), with the root file having only context7 enabled versus 12 in the profile. The desktop-spawned npx MCP tree shows multiple MCP servers running as children of intermediate processes rather than directly under the desktop app PID 35959.

## Facts
- Root config.yaml inode 703994463, size 27365, modified Aug 29; profiles/default/config.yaml inode 693269836, size 10194, modified Aug 27 — they are different files
- Root config.yaml (HERMES_HOME=/Users/davec/.hermes) has 1 enabled server: context7
- profiles/default/config.yaml has 12 enabled servers: agentmemory, cloudflare, context7, brave-search, apple-mcp, macos-community, browser-tools, iMCP, sequential-thinking, redmine, docmost, Homebrew
- Desktop-spawned npx MCP processes (PIDs 36440-36659) run under intermediate PIDs (36433-36510), not directly under desktop app PID 35959
- PID 36440 (agentmemory standalone.mjs) has parent PID 36433

## Concepts
- MCP servers
- hermes config
- process tree
- YAML configuration
- enabled servers

## Files
- `/Users/davec/.hermes/config.yaml`
- `/Users/davec/.hermes/profiles/default/config.yaml`

_Importance: 5 · Confidence: 1_
