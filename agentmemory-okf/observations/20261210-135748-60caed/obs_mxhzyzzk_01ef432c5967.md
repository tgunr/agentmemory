---
type: discovery
title: Skill view: project-new skill definition
description: Tool returned project-new skill metadata and workflow content
resource: agentmemory://observation/obs_mxhzyzzk_01ef432c5967
tags: ["project-new skill", "Hermes Desktop Projects", "SQLite project registry", "project scaffolding", "discovery"]
timestamp: 2026-12-10T20:16:11.696007+00:00
source: agentmemory
session_id: 20261210_135748_60caed
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete definition for the project-new skill, which governs creating new project workspaces in the Hermes Desktop Projects system. It reveals that project metadata lives in a SQLite registry at ~/.hermes/projects.db, legacy YAML files under profiles/ are retired, and a multi-step clarification workflow must precede any project creation or registration.

## Facts
- Tool: skill_view with input name project-new; status ok, success true
- Skill description: Use when creating a new project workspace; tags: project, workspace, setup, brief
- Canonical registry: ~/.hermes/projects.db (SQLite) with tables projects, project_folders, project_meta
- projects.yaml files under profiles/ are retired; all metadata lives in projects.db
- desktop_project tool creates/switches projects; direct SQLite used for queries, updates, and setting parent_id
- Workflow requires one clarify call before any directory creation, DB write, git init, or desktop_project call
- Steps cover: project name/description, category, parent project, folder location, scaffold (work/, assets/, deliverables/, notes/, archive/), migration

## Concepts
- project-new skill
- Hermes Desktop Projects
- SQLite project registry
- project scaffolding

## Files
- `~/.hermes/projects.db`

_Importance: 5 · Confidence: 1_
