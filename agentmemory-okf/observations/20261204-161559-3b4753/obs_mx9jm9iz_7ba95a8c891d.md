---
type: subagent
title: Viewed systematic-debugging skill definition
description: skill_view returned skill metadata and 4-phase debugging methodology
resource: agentmemory://observation/obs_mx9jm9iz_7ba95a8c891d
tags: ["systematic debugging", "root cause analysis", "4-phase debugging methodology", "subagent"]
timestamp: 2026-12-04T22:16:14.267015+00:00
source: agentmemory
session_id: 20261204_161559_3b4753
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the systematic-debugging skill definition, which outlines a 4-phase root cause debugging methodology emphasizing that no fixes should be attempted without root cause investigation first. The skill includes detailed guidance for Phase 1 investigation steps such as reading error messages, reproducing bugs, checking git history, and instrumenting multi-component systems.

## Facts
- Skill name: systematic-debugging, version 1.1.0, author: Hermes Agent
- Description: 4-phase root cause debugging: understand bugs before fixing
- Core principle: Always find root cause before attempting fixes; symptom fixes are failure
- Tags: debugging, troubleshooting, problem-solving, root-cause, investigation
- Related skills: test-driven-development, plan, subagent-driven-development
- Platforms: linux, macos, windows
- Phase 1 covers reading error messages, reproducing consistently, checking recent changes, and gathering evidence in multi-component systems

## Concepts
- systematic debugging
- root cause analysis
- 4-phase debugging methodology

## Files
- `skill:systematic-debugging`

_Importance: 3 · Confidence: 1_
