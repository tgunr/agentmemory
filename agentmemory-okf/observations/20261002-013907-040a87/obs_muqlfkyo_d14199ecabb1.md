---
type: discovery
title: Hermes configuration and project file discovery
description: Inspecting application support files and project stores
resource: agentmemory://observation/obs_muqlfkyo_d14199ecabb1
tags: ["application configuration", "project management", "SSH connectivity", "SQLite databases", "YAML configuration", "discovery"]
timestamp: 2026-10-02T06:39:59.709917+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

The agent executed a script to inspect Hermes application settings and locate project-related files. This revealed the directory structure, connection settings, and the locations of various project databases and YAML configurations across different profiles.

## Facts
- Hermes project directory is set to /Volumes/davec
- Active profile is 'default'
- Connections include 'local' and an SSH connection to 'pve' (10.1.2.1)
- Project data is stored in multiple formats: .db (SQLite), .yaml, and .json
- Profiles discovered: ai, cc, default, designer

## Concepts
- application configuration
- project management
- SSH connectivity
- SQLite databases
- YAML configuration

## Files
- `~/Library/Application Support/Hermes/project-dir.json`
- `~/Library/Application Support/Hermes/active-profile.json`
- `~/Library/Application Support/Hermes/connections.json`
- `~/.hermes/profiles/default/projects.db`
- `~/.hermes/profiles/cc/projects.yaml`

_Importance: 5 · Confidence: 1_
