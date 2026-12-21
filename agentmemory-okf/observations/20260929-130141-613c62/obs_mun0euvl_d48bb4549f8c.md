---
type: discovery
title: Viewed project-workspace-setup skill documentation
description: skill_view returned skill v1.1.0 for setting up project workspaces in Hermes profiles
resource: agentmemory://observation/obs_mun0euvl_d48bb4549f8c
tags: ["project workspace setup", "projects.yaml registry", "Hermes profile", "Samba mount /Volumes/projects", "TCC security context EPERM", "discovery"]
timestamp: 2026-09-29T18:28:15.435717+00:00
source: agentmemory
session_id: 20260929_130141_613c62
importance: 5
confidence: 1
---
# Summary

The agent viewed the project-workspace-setup skill, which defines how to create a new project workspace in the active Hermes profile. The skill covers registering projects in projects.yaml, creating directory structure on the Samba share /Volumes/projects, and notes that the SSH terminal backend cannot write to Samba mounts due to TCC security context restrictions.

## Facts
- Skill name: project-workspace-setup, version 1.1.0
- Tags: project, workspace, setup, brief, cnc
- Active profile determined by system prompt line `Active Hermes profile: <name>`, environment variable, or default `default`
- Canonical projects registry: `~/.hermes/profiles/<PROFILE>/projects.yaml`
- Standard entry format includes name, description, category, tags, status, path, notes, created, updated, and project_order list
- Canonical project location is Samba share `/Volumes/projects/<PROJECT_NAME>` with subdirs work, assets, deliverables, notes, archive
- Home-profile subdir `~/.hermes/profiles/<PROFILE>/workspace/` is NOT where projects live
- Hermes SSH terminal cannot write to `/Volumes/projects` due to EPERM/TCC security context; must route through GUI session
- Example registry gap: TiltPal iOS/Swift app at `/Users/davec/Work/TiltPal`

## Concepts
- project workspace setup
- projects.yaml registry
- Hermes profile
- Samba mount /Volumes/projects
- TCC security context EPERM

## Files
- `~/.hermes/profiles/<PROFILE>/projects.yaml`
- `/Volumes/projects/<PROJECT_NAME>`
- `~/.hermes/profiles/<PROFILE>/workspace/`

_Importance: 5 · Confidence: 1_
