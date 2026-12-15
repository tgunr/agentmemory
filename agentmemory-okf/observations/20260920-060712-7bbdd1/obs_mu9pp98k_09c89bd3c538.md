---
type: discovery
title: Skill Discovery: project-workspace-setup
description: Detailed specification for project workspace initialization
resource: agentmemory://observation/obs_mu9pp98k_09c89bd3c538
tags: ["project workspace setup", "Hermes profile", "projects.yaml registry", "Samba mount permissions", "TCC security context", "osascript automation", "discovery"]
timestamp: 2026-09-20T11:07:24.546829+00:00
source: agentmemory
session_id: 20260920_060712_7bbdd1
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the project workspace setup skill. This skill defines how to register projects in projects.yaml and create a standard directory structure, including critical workarounds for Samba mount permissions in SSH sessions.

## Facts
- Skill 'project-workspace-setup' automates project creation in the active Hermes profile.
- Canonical registry is located at ~/.hermes/profiles/<PROFILE>/projects.yaml.
- Project files must be stored in /Volumes/projects/<PROJECT_NAME> via Samba.
- Samba write restriction: SSH terminal cannot write to /Volumes/projects due to TCC; must use osascript/iTerm workaround.
- Workspace structure includes: work, assets, deliverables, notes, archive.

## Concepts
- project workspace setup
- Hermes profile
- projects.yaml registry
- Samba mount permissions
- TCC security context
- osascript automation

## Files
- `~/.hermes/profiles/<PROFILE>/projects.yaml`
- `/Volumes/projects/<PROJECT_NAME>/{work,assets,deliverables,notes,archive}`

_Importance: 5 · Confidence: 1_
