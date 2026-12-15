---
type: discovery
title: Skill Discovery: project-context
description: Reviewing the project-context skill documentation
resource: agentmemory://observation/obs_mx90hg2f_fb54a9e9c5bd
tags: ["context injection", "AGENTS.md", "token optimization", "repository auditing", "agent onboarding", "discovery"]
timestamp: 2026-12-04T13:20:36.759190+00:00
source: agentmemory
session_id: 20261204_072029_8e587a
importance: 5
confidence: 1
---
# Summary

The agent retrieved the documentation for the 'project-context' skill. This skill is designed to optimize agentic workflows by creating and maintaining standardized project context files (e.g., AGENTS.md) to reduce redundant discovery and token usage.

## Facts
- The skill 'project-context' is used to write/audit repo context files like AGENTS.md, .hermes.md, CLAUDE.md, or .cursorrules.
- Context files prevent agents from rediscovering project structures and save tokens.
- Precedence order for loading: .hermes.md > AGENTS.md > CLAUDE.md > .cursorrules.
- The skill provides scripts: audit_repo.py for skeleton generation and verify_injection.py for testing injection.
- AGENTS.md files can be scoped per-directory in a git root chain.

## Concepts
- context injection
- AGENTS.md
- token optimization
- repository auditing
- agent onboarding

## Files
- `~/.hermes/skills/software-development/project-context/scripts/audit_repo.py`
- `~/.hermes/skills/software-development/project-context/scripts/verify_injection.py`

_Importance: 5 · Confidence: 1_
