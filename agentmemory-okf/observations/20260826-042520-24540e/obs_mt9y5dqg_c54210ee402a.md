---
type: Observation
title: Created codebase-workspace skill
description: New productivity skill for managing repo-modification sandboxes
resource: agentmemory://observation/obs_mt9y5dqg_c54210ee402a
tags: ["repo-modification workspace", "sandboxing", "project registry", "git submodule management", "ai-profile", "observation"]
timestamp: 2026-08-26T10:24:11.462065+00:00
source: agentmemory
session_id: 20260826_042520_24540e
importance: 7
confidence: 1
---
# Summary

A new skill 'codebase-workspace' was created to manage the setup of isolated development environments. It implements a specific workflow for resolving paths via a registry and ensuring source repositories remain clean by scaffolding work in dedicated volumes.

## Facts
- Skill name: codebase-workspace
- Purpose: Sets up a sandbox workspace for modifying repositories without polluting the source git trees.
- Workspace convention for 'ai' profile: /Volumes/AI/ai/workspace/<NAME>
- Registry: Uses ~/.hermes/profiles/<PROFILE>/projects.yaml to map names to paths.
- Mandatory workspace directories: work/, assets/, deliverables/, notes/, archive/
- Supports target_repos: mapping for tracking source repositories being modified.

## Concepts
- repo-modification workspace
- sandboxing
- project registry
- git submodule management
- ai-profile

## Files
- `productivity/codebase-workspace`
- `/Users/davec/.hermes/profiles/ai/skills/productivity/codebase-workspace/SKILL.md`

_Importance: 7 · Confidence: 1_
