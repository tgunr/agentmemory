---
type: Observation
title: Viewed systematic-debugging skill definition
description: skill_view tool returned skill content for systematic-debugging v1.1.0
resource: agentmemory://observation/obs_mx9d7s6f_350ede2b10cb
tags: ["systematic debugging", "root cause analysis", "4-phase debugging methodology", "observation"]
timestamp: 2026-12-04T19:17:00.903135+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the full definition of the systematic-debugging skill, which prescribes a 4-phase root cause debugging methodology. The core rule is that no fixes may be attempted before completing root cause investigation, especially under time pressure. This matters because it establishes the debugging standard the agent should follow when encountering technical issues.

## Facts
- Tool: skill_view with name "systematic-debugging"
- Skill version: 1.1.0, author: Hermes Agent (adapted from obra/superpowers), license: MIT
- Platforms: linux, macos, windows
- Core principle: ALWAYS find root cause before attempting fixes; Iron Law: NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
- Four-phase process: Phase 1 is Root Cause Investigation (read error messages, reproduce consistently, check recent changes, gather evidence in multi-component systems)
- Related skills: test-driven-development, plan, subagent-driven-development
- Tags: debugging, troubleshooting, problem-solving, root-cause, investigation
- Tool call succeeded in 264ms, task_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- systematic debugging
- root cause analysis
- 4-phase debugging methodology

_Importance: 3 · Confidence: 1_
