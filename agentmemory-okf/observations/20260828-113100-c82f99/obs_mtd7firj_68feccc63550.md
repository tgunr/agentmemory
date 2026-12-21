---
type: conversation
title: Epoxy KB capture strategy decided via clarify hook
description: post_tool_call clarify for epoxy problems/solutions wiring
resource: agentmemory://observation/obs_mtd7firj_68feccc63550
tags: ["knowledge base", "documentation pointer", "epoxy remediation", "AGENTS.md", "conversation"]
timestamp: 2026-08-28T17:07:19.613038+00:00
source: agentmemory
session_id: 20260828_113100_c82f99
importance: 5
confidence: 1
---
# Summary

A clarify hook prompted the user to choose how epoxy problems and solutions should be captured and connected to epoxy sessions. The user chose to maintain the global knowledge base and add a pointer in epoxy/AGENTS.md, establishing a hybrid documentation approach rather than a project-scoped file or per-session ad-hoc handling.

## Facts
- Tool used: clarify, triggered by post_tool_call hook
- Question asked: How should epoxy problems/solutions be captured and wired into epoxy sessions?
- Choices offered: Keep global KB + add pointer in epoxy/AGENTS.md (Recommended); Create epoxy-scoped EPOXY-REMEDIES.md inside the project; Leave as-is
- User selected: Keep global KB + add pointer in epoxy/AGENTS.md
- multi_select was false

## Concepts
- knowledge base
- documentation pointer
- epoxy remediation
- AGENTS.md

## Files
- `epoxy/AGENTS.md`

_Importance: 5 · Confidence: 1_
