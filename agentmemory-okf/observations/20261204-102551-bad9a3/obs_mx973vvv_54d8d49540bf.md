---
type: discovery
title: Skill Discovery: project-context
description: Details on the skill for generating project context files
resource: agentmemory://observation/obs_mx973vvv_54d8d49540bf
tags: ["project context", "AGENTS.md", "agent onboarding", "token optimization", "repository auditing", "discovery"]
timestamp: 2026-12-04T16:26:01.387024+00:00
source: agentmemory
session_id: 20261204_102551_bad9a3
importance: 5
confidence: 1
---
# Summary

Discovered the 'project-context' skill which provides a methodology for creating documentation (like AGENTS.md) that helps AI agents understand a repository's structure and rules quickly. This reduces token consumption and improves task accuracy by preventing the agent from "rediscovering" the codebase.

## Facts
- The skill 'project-context' is used to write AGENTS.md or similar files to prevent agent rediscovery.
- Supported context file names (in priority order): .hermes.md, AGENTS.md, CLAUDE.md, .cursorrules.
- Uses audit_repo.py to probe the repo tree, manifests, and tests to generate a skeleton.
- Uses verify_injection.py to confirm the file is correctly injected into the agent's session.
- Target size for context files is approximately 2–4 KB.

## Concepts
- project context
- AGENTS.md
- agent onboarding
- token optimization
- repository auditing

## Files
- `~/.hermes/skills/software-development/project-context/scripts/audit_repo.py`
- `~/.hermes/skills/software-development/project-context/scripts/verify_injection.py`

_Importance: 5 · Confidence: 1_
