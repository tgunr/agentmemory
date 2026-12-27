---
type: discovery
title: GitHub skill viewed via skill_view
description: User inspected the 'github' skill definition
resource: agentmemory://observation/obs_muwg8pf7_7802d881c65d
tags: ["GitHub", "gh CLI", "Hermes skill system", "pull-requests", "code-review", "discovery"]
timestamp: 2026-10-06T09:01:17.873635+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 5
confidence: 1
---
# Summary

The user invoked skill_view for the 'github' skill to inspect its definition. The skill consolidates six former skills and routes workflows (auth, issues, PR lifecycle, issue-to-PR, code review, repo management) to dedicated reference files. Readiness is confirmed as available with no setup required.

## Facts
- Skill name: github, version 2.0.0, author: Ben Barclay (benbarclay), Hermes Agent
- Description: GitHub via gh CLI covering PRs, issues, reviews, repos, auth
- Skill path: software-development/github/SKILL.md; directory: /Users/davec/.hermes/skills/software-development/github
- Tags: github, gh, git, pull-requests, issues, code-review, repos, auth, ci
- Readiness status: available; setup_needed: false; no missing credentials or commands
- Core discipline: preflight `gh auth status` once per session; prefer `gh` over raw REST; verify CI and merge state via fresh `gh` reads
- Related skills: codebase-inspection, requesting-code-review

## Concepts
- GitHub
- gh CLI
- Hermes skill system
- pull-requests
- code-review

## Files
- `software-development/github/SKILL.md`
- `/Users/davec/.hermes/skills/software-development/github/SKILL.md`

_Importance: 5 · Confidence: 1_
