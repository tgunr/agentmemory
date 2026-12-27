---
type: discovery
title: Viewed project-workspace-setup skill definition
description: Tool: skill_view, name: project-workspace-setup
resource: agentmemory://observation/obs_mtbgfppo_6910f37ef501
tags: ["Hermes profile", "projects.yaml registry", "Samba mount write restriction", "project workspace setup", "discovery"]
timestamp: 2026-08-27T11:43:52.800714+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 5
confidence: 1
---
# Summary

The agent invoked skill_view for project-workspace-setup (v1.1.0), retrieving the full skill definition. The skill describes setting up a new project workspace in the active Hermes profile: checking projects.yaml before asking users for locations, registering new projects in the canonical project-name-to-folder map, creating directory structure at /Volumes/projects/<PROJECT_NAME>, and notes that SSH terminal backend cannot write to Samba mounts due to TCC security context, requiring GUI session routing. Originally designed for CNC projects but applicable to any domain.

## Facts
- Skill name: project-workspace-setup, version 1.1.0
- Tags: project, workspace, setup, brief, cnc
- Registers projects in active profile's projects.yaml (~/.hermes/profiles/<PROFILE>/projects.yaml)
- Active profile determined from system prompt, environment variable, or default
- Project directories created at /Volumes/projects/<PROJECT_NAME>/{work,assets,deliverables,notes,archive} on Samba share
- SSH terminal backend cannot write to Samba mounts (EPERM), must route through GUI session
- Originally CNC-focused but reusable for any project domain

## Concepts
- Hermes profile
- projects.yaml registry
- Samba mount write restriction
- project workspace setup

## Files
- `~/.hermes/profiles/<PROFILE>/projects.yaml`
- `/Volumes/projects/<PROJECT_NAME>/`

_Importance: 5 · Confidence: 1_
