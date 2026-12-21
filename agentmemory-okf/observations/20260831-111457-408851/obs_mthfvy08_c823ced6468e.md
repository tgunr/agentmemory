---
type: discovery
title: agent-context-migration skill viewed
description: skill_view retrieved Hermes skill for migrating coding-agent rules and memories
resource: agentmemory://observation/obs_mthfvy08_c823ced6468e
tags: ["Hermes context migration", "coding agent rules migration", "Hermes context priority", "discovery"]
timestamp: 2026-08-31T16:15:07.494872+00:00
source: agentmemory
session_id: 20260831_111457_408851
importance: 5
confidence: 1
---
# Summary

The skill_view tool returned the full definition of the agent-context-migration skill, which describes how to translate rules, memories, instructions, and workflows from other coding agents (Kilo Code, Claude Code, Cursor, Codex) into Hermes-native context files, memory, and skills. The skill emphasizes that Hermes only automatically obeys Hermes-native context and provides a first-match-wins context priority hierarchy plus mapping guidance for Kilo Code specifically.

## Facts
- Skill name: agent-context-migration, version 1.0.0, author Hermes Agent, license MIT
- Tags: Hermes, Context Files, Memory, Kilo Code, Claude Code, Cursor
- Related skills: hermes-agent, hermes-agent-skill-authoring
- Hermes project context priority: .hermes.md/HERMES.md > AGENTS.md/agents.md > CLAUDE.md/claude.md > .cursorrules and .cursor/rules/*.mdc
- Global identity uses SOUL.md; bounded memory uses ~/.hermes/memories/MEMORY.md and USER.md; reusable workflows use ~/.hermes/skills/<name>/SKILL.md
- Kilo Code source locations include ~/.kilocode/rules/*.md, .kilocode/rules/*.md, kilo.jsonc instructions, .kilocode/skills/, and legacy files like .kilocoderules/.roorules/.clinerules

## Concepts
- Hermes context migration
- coding agent rules migration
- Hermes context priority

_Importance: 5 · Confidence: 1_
