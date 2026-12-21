---
type: subagent
title: project-context skill definition retrieved via skill_view
description: Tool call returned full skill content for managing repo AGENTS.md context files
resource: agentmemory://observation/obs_mxf08qgx_f9e0294eb15d
tags: ["AGENTS.md", "project context", "context file injection", "Hermes agent", "repository onboarding", "subagent"]
timestamp: 2026-12-08T18:00:27.393935+00:00
source: agentmemory
session_id: local-87b19e787e0df075e2431149ef544ec9417eb902a6b4fdf37fd691383558340f
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the complete project-context skill definition, which manages AGENTS.md-style context files injected into AI agent sessions to reduce token waste and prevent rediscovery. It covers auditing repos for existing context files, writing new ones, and verifying injection, with detailed precedence rules across multiple config file names and directory levels.

## Facts
- Skill name: project-context; description: "Write repo AGENTS.md so agents stop rediscovering."
- Version: 0.1.0, author: Hermes Agent, license: MIT
- Tags: Agents-md, Context, Tokens, Onboarding, Repos
- Loaded file names, first hit wins: .hermes.md > AGENTS.md > CLAUDE.md > .cursorrules
- AGENTS.md scope: directory chain git root → cwd, each dir contributes its own file
- Per-directory precedence: AGENTS.override.md > AGENTS.md > agents.md
- Target context file size: ~2–4 KB
- Scripts: audit_repo.py and verify_injection.py under ~/.hermes/skills/software-development/project-context/scripts/
- Wired as /audit-context [repo-path] in quick_commands with command: ... audit_repo.py "$1"
- verify_injection.py re-execs into $HERMES_HOME/hermes-agent/.venv/bin/python3 which has ruamel.yaml
- SOUL.md is a separate slot always loaded from HERMES_HOME, not project context

## Concepts
- AGENTS.md
- project context
- context file injection
- Hermes agent
- repository onboarding

## Files
- `~/.hermes/skills/software-development/project-context/scripts/audit_repo.py`
- `~/.hermes/skills/software-development/project-context/scripts/verify_injection.py`
- `AGENTS.md`
- `.hermes.md`
- `CLAUDE.md`
- `.cursorrules`
- `SOUL.md`

_Importance: 5 · Confidence: 1_
