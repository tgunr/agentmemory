---
type: discovery
title: Project Workspace Setup skill definition
description: Viewed skill project-workspace-setup v1.1.0
resource: agentmemory://observation/obs_mtbod337_0e49e634d7c5
tags: ["Hermes profile", "projects.yaml registry", "project workspace scaffolding", "Samba mount TCC permission", "CNC project setup", "discovery"]
timestamp: 2026-08-27T15:25:47.102885+00:00
source: agentmemory
session_id: 20260827_101104_eb3618
importance: 5
confidence: 1
---
# Summary

Viewed the project-workspace-setup skill definition, which describes how to register a new project in the active Hermes profile's projects.yaml and scaffold its workspace directory. The skill emphasizes resolving existing project paths from the registry before asking users, avoiding repeated prompts for known project locations. It also documents a Samba write limitation where the SSH terminal backend cannot write to /Volumes/projects due to separate TCC security contexts.

## Facts
- Skill name: project-workspace-setup, version 1.1.0, tags: project, workspace, setup, brief, cnc
- Writes projects.yaml registry entry to active Hermes profile: ~/.hermes/profiles/<PROFILE>/projects.yaml
- Creates workspace directory at /Volumes/projects/<PROJECT_NAME>/{work,assets,deliverables,notes,archive}
- Hermes SSH terminal backend cannot write to /Volumes/projects due to TCC security context (EPERM); route through GUI session using osascript
- Originally designed for CNC but reusable for any project domain; CNC-specific brief sections are optional
- projects.yaml entry format includes name, description, category, tags, status, path, notes, created, updated, and project_order list

## Concepts
- Hermes profile
- projects.yaml registry
- project workspace scaffolding
- Samba mount TCC permission
- CNC project setup

## Files
- `~/.hermes/profiles/<PROFILE>/projects.yaml`
- `/Volumes/projects/<PROJECT_NAME>`

_Importance: 5 · Confidence: 1_
