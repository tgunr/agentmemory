---
type: discovery
title: Project Workspace Setup skill viewed via skill_view
description: skill_view input name: project-workspace-setup
resource: agentmemory://observation/obs_muwdyuk7_a441d9b073dc
tags: ["project workspace setup", "projects.yaml registry", "Hermes profile", "Samba mount write restriction EPERM", "CNC brief template", "discovery"]
timestamp: 2026-10-06T07:57:38.741191+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 5
confidence: 1
---
# Summary

The agent viewed the project-workspace-setup skill definition to understand how to create a new project workspace in the active Hermes profile. The skill covers registering projects in projects.yaml, creating directory structure at /Volumes/projects/<PROJECT_NAME>, and notes a Samba write restriction requiring GUI-session routing for writes to that mount.

## Facts
- Skill name: project-workspace-setup, version 1.1.0, tags: project, workspace, setup, brief, cnc
- Sets up project workspace in active Hermes profile: projects.yaml entry, directory structure, brief template
- projects.yaml canonical path: ~/.hermes/profiles/<PROFILE>/projects.yaml; scan other profiles if no match
- Canonical project location: /Volumes/projects/<PROJECT_NAME> with subdirs work, assets, deliverables, notes, archive
- Hermes SSH terminal backend cannot write to /Volumes/projects (Samba mount) — EPERM; route via GUI session/osascript iTerm
- projects.yaml entry format includes name, description, category, tags, status, path, notes, created, updated, and project_order list
- Originally designed for CNC but reusable for any project type; CNC-specific brief sections optional

## Concepts
- project workspace setup
- projects.yaml registry
- Hermes profile
- Samba mount write restriction EPERM
- CNC brief template

## Files
- `~/.hermes/profiles/<PROFILE>/projects.yaml`
- `/Volumes/projects/<PROJECT_NAME>`

_Importance: 5 · Confidence: 1_
