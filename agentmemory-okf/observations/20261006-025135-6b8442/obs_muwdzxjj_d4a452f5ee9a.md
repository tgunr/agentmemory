---
type: discovery
title: Inspect Hermes profile and configuration
description: Examining ~/.hermes/profiles/default for environment setup
resource: agentmemory://observation/obs_muwdzxjj_d4a452f5ee9a
tags: ["agent configuration", "quick commands", "profile management", "SOUL.md", "discovery"]
timestamp: 2026-10-06T07:58:29.260788+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The user inspected the Hermes default profile directory to understand the environment configuration. This revealed the location of the config file, the presence of SOUL.md files, and the specific Python-based quick commands available to the agent.

## Facts
- HERMES_HOME is set to /Users/davec/.hermes
- config.yaml defines several quick_commands including route, classify, optimize, and session-related scripts
- SOUL.md exists in both ~/.hermes/ and ~/.hermes/profiles/default/
- quick_commands map to various Python scripts in ~/sources/hermes-knowledge/skills/

## Concepts
- agent configuration
- quick commands
- profile management
- SOUL.md

## Files
- `~/.hermes/profiles/default/config.yaml`
- `~/.hermes/SOUL.md`
- `~/.hermes/profiles/default/SOUL.md`

_Importance: 5 · Confidence: 1_
