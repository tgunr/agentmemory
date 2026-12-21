---
type: subagent
title: Viewed project-context skill definition
description: skill_view for skill "project-context" (AGENTS.md / repo context injection)
resource: agentmemory://observation/obs_muwel1lb_6c576dcede56
tags: ["AGENTS.md", "repo context injection", "token discipline", "Hermes skills", "subagent"]
timestamp: 2026-10-06T08:14:54.283236+00:00
source: agentmemory
session_id: 20261006_025135_6b8442
importance: 4
confidence: 1
---
# Summary

The agent viewed the project-context skill definition, which describes how Hermes audits and writes AGENTS.md-style context files for repos to prevent token waste and rediscovery. The skill covers file precedence, directory scoping, audit/draft procedures, and token discipline for ~2–4 KB context files. SOUL.md is explicitly excluded as a separate persona slot.

## Facts
- Skill name: project-context, version 0.1.0, author Hermes Agent, license MIT
- Context file names checked in order: .hermes.md > AGENTS.md > CLAUDE.md > .cursorrules
- Per-directory precedence: AGENTS.override.md > AGENTS.md > agents.md
- Scope: directory chain from git root to cwd, each directory contributes its own file
- Target size: ~2–4 KB with sections: purpose, file map, verify commands, conventions, token discipline
- Scripts: scripts/audit_repo.py and scripts/verify_injection.py under ~/.hermes/skills/software-development/project-context/
- SOUL.md is a separate persona slot loaded from HERMES_HOME, not project context

## Concepts
- AGENTS.md
- repo context injection
- token discipline
- Hermes skills

## Files
- `~/.hermes/skills/software-development/project-context/scripts/audit_repo.py`
- `~/.hermes/skills/software-development/project-context/scripts/verify_injection.py`

_Importance: 4 · Confidence: 1_
