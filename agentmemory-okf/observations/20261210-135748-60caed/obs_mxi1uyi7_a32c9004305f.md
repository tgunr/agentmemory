---
type: discovery
title: project-new skill documentation retrieved via skill_view
description: Hermes Desktop Projects system skill for creating new project workspaces
resource: agentmemory://observation/obs_mxi1uyi7_a32c9004305f
tags: ["SQLite project registry", "project nesting via parent_id", "directory scaffold convention", "clarify-first workflow", "discovery"]
timestamp: 2026-12-10T21:09:02.383652+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

A post_tool_call observation captured the project-new skill content, which defines how to create a new project workspace in the Hermes Desktop Projects system. The skill establishes projects.db (SQLite) as the canonical registry, retires projects.yaml, and prescribes a clarify-first workflow before creating directories, registering projects, or initializing git. This matters because it defines the project scaffolding and nesting conventions the agent must follow.

## Facts
- Skill name: project-new, version 2.0.0, tags: project, workspace, setup, brief
- Canonical project registry is ~/.hermes/projects.db (SQLite) with tables projects, project_folders, project_meta
- projects.yaml files under profiles/ are retired; all metadata lives in projects.db
- desktop_project tool creates/switches projects; direct SQLite used for queries, updates, and setting parent_id
- Project nesting uses parent_id; nested primary_path is typically <parent_path>/<child_name>
- Workflow requires one clarify call first covering name, description, category, parent project, folder location, scaffold, and migration

## Concepts
- SQLite project registry
- project nesting via parent_id
- directory scaffold convention
- clarify-first workflow

## Files
- `~/.hermes/projects.db`
- `profiles/projects.yaml`

_Importance: 5 · Confidence: 1_
