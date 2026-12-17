---
type: discovery
title: Skill Discovery: project-workspace-setup
description: Reviewing instructions for project workspace initialization
resource: agentmemory://observation/obs_mwz7rd3j_7a81f340d2bf
tags: ["workspace scaffolding", "project registry", "Hermes profiles", "project-workspace-setup", "discovery"]
timestamp: 2026-11-27T16:46:35.023900+00:00
source: agentmemory
session_id: local-a1c8daa656ac76f7d4002dc0f4c350fa2cc704db0891fa8482711b69ef0eac5c
importance: 5
confidence: 1
---
# Summary

The agent retrieved the definition for the `project-workspace-setup` skill. This skill provides a strict protocol for initializing new projects, emphasizing user clarification over automated guessing to maintain registry integrity in `projects.yaml`.

## Facts
- The skill `project-workspace-setup` is used to scaffold new project workspaces within an active Hermes profile.
- Initialization requires answering three specific questions: Project name/description/existing sources, Category (software, making, writing, etc.), and Project folder location.
- The skill must reconcile information with `projects.yaml` located in `~/.hermes/profiles/<PROFILE>/projects.yaml` to avoid duplicates.
- The skill prohibits creating any files (directories, git, yaml, etc.) until all three clarification questions are answered.

## Concepts
- workspace scaffolding
- project registry
- Hermes profiles
- project-workspace-setup

## Files
- `~/.hermes/profiles/<PROFILE>/projects.yaml`

_Importance: 5 · Confidence: 1_
