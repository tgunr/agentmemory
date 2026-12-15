---
type: discovery
title: Skill Discovery: project-workspace-setup
description: Exploring workspace initialization procedures
resource: agentmemory://observation/obs_mwxlv658_80e8ca31f3b0
tags: ["project scaffolding", "Hermes profile", "workspace initialization", "configuration management", "discovery"]
timestamp: 2026-11-26T13:45:54.908811+00:00
source: agentmemory
session_id: local-5aa66af51acc445b19d52c980c134321e24d7b7b19a011287d79f01b13c8ee6e
importance: 5
confidence: 1
---
# Summary

The agent discovered the documentation for the 'project-workspace-setup' skill. This skill defines a strict protocol for initializing new projects, requiring explicit user input for name, category, and path before any file operations occur to prevent incorrect scaffolding.

## Facts
- Skill 'project-workspace-setup' is used to scaffold new project workspaces within an active Hermes profile.
- Initialization requires answering three mandatory questions: Project name/description/existing sources, Category, and Project folder location.
- The skill uses `projects.yaml` as the canonical project-name to folder map.
- The `projects.yaml` file is located at `~/.hermes/profiles/<PROFILE>/projects.yaml`.
- Default project path is `/Volumes/projects/<PROJECT_NAME>`.

## Concepts
- project scaffolding
- Hermes profile
- workspace initialization
- configuration management

## Files
- `~/.hermes/profiles/<PROFILE>/projects.yaml`

_Importance: 5 · Confidence: 1_
