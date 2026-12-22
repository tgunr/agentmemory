---
type: FileRead
title: Viewed parked-mode skill definition
description: skill_view retrieved agent-behavior/parked-mode/SKILL.md
resource: agentmemory://observation/obs_mxvzew7m_1be29f2ff6e1
tags: ["parked mode", "scaffolding detection", "non-fabrication behavior", "fileread"]
timestamp: 2026-12-20T15:09:20.146079+00:00
source: agentmemory
session_id: local-3cc4ccffd0d3b01f1563c7f71cd68e580165ba4b7b8be36b58a915ad23343f85
importance: 4
confidence: 1
---
# Summary

The skill_view tool returned the full parked-mode skill, which defines how the agent should handle turns containing only scaffolding artifacts (session resets, interrupts, greetings, state-echoes) with no actionable instruction. The skill mandates staying parked quietly with a single short acknowledgment rather than inventing work, and dropping parked mode immediately when a real instruction arrives.

## Facts
- Skill name: parked-mode
- Description: Park on scaffolding-only turns with no real instruction
- File path: agent-behavior/parked-mode/SKILL.md
- Skill directory: /Users/davec/.hermes/profiles/systems/skills/agent-behavior/parked-mode
- Readiness status: available; setup_needed: false
- Linked reference: references/scaffolding-patterns.md
- Core rule: detect verb+object instruction; if none exists, emit one minimal honest acknowledgment and do not fabricate tasks

## Concepts
- parked mode
- scaffolding detection
- non-fabrication behavior

## Files
- `agent-behavior/parked-mode/SKILL.md`

_Importance: 4 · Confidence: 1_
