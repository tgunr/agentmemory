---
type: Search
title: Located duplicate skill definitions for agentmemory-hermes-integration and affinity-workflows
description: Grep of ~/.hermes/skills for matching SKILL.md files plus directory listings
resource: agentmemory://observation/obs_mu73hjkc_170cf2c404ef
tags: ["Hermes skills", "SKILL.md frontmatter", "skill duplication or shadowing", "search"]
timestamp: 2026-09-18T15:10:00.777356+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 2
confidence: 1
---
# Summary

A search checked for duplicate SKILL.md definitions in the Hermes skills tree and mapped where two skills are installed. This is relevant for detecting shadowing or nested skill packages before editing or invoking them.

## Facts
- agentmemory-hermes-integration SKILL.md exists at both /Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md and /Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md
- affinity-workflows SKILL.md exists at both /Users/davec/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md and /Users/davec/.hermes/skills/creative/affinity-workflows/SKILL.md
- The nested affinity-workflows/affinity-workflows directory contains only SKILL.md, 2909 bytes, modified Jul 6 18:02, with owner-only permissions
- The head -30 listing of autonomous-ai-agents shows 30 entries including DESCRIPTION.md and hermes-* skills such as hermes-cron and hermes-mcp-management, plus model/provider skills like model-switch and ollama-model-picker-triage

## Concepts
- Hermes skills
- SKILL.md frontmatter
- skill duplication or shadowing

## Files
- `/Users/davec/.hermes/skills/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/autonomous-ai-agents/agentmemory-hermes-integration/SKILL.md`
- `/Users/davec/.hermes/skills/creative/affinity-workflows/SKILL.md`
- `/Users/davec/.hermes/skills/creative/affinity-workflows/affinity-workflows/SKILL.md`

_Importance: 2 · Confidence: 1_
