---
type: CommandRun
title: Skill directory duplicate name scan
description: Scanned /Users/davec/.hermes/skills for SKILL.md name collisions
resource: agentmemory://observation/obs_mu72yecz_b8853ba1aaa6
tags: ["skill name deduplication", "SKILL.md metadata parsing", "hermes skills directory layout", "commandrun"]
timestamp: 2026-09-18T14:55:07.564273+00:00
source: agentmemory
session_id: 20260918_073416_f1006f
importance: 5
confidence: 1
---
# Summary

A Python script walked the local skills tree, extracted name: fields from SKILL.md files, and identified two skill-name duplicates: one nested directory duplicate and one cross-directory duplicate between local and external skill sources. This matters because duplicate names can cause skill resolution conflicts in the Hermes skill system.

## Facts
- 190 total skill directories scanned
- Duplicate name "affinity-workflows" found in creative/affinity-workflows and creative/affinity-workflows/affinity-workflows
- Duplicate name "agentmemory-hermes-integration" found in agentmemory-hermes-integration and autonomous-ai-agents/agentmemory-hermes-integration
- External skill directories exist under ~/sources/hermes-knowledge/skills: autonomous-ai-agents, cnc-cam, creative, research

## Concepts
- skill name deduplication
- SKILL.md metadata parsing
- hermes skills directory layout

## Files
- `/Users/davec/.hermes/skills`
- `~/sources/hermes-knowledge/skills`

_Importance: 5 · Confidence: 1_
