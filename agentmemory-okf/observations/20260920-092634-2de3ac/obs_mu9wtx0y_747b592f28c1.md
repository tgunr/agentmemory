---
type: discovery
title: Skill Discovery: plan
description: Detailed documentation for the planning skill
resource: agentmemory://observation/obs_mu9wtx0y_747b592f28c1
tags: ["plan-mode", "subagent-driven-development", "test-driven-development", "implementation planning", "discovery"]
timestamp: 2026-09-20T14:26:59.312667+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The agent inspected the 'plan' skill to understand its capabilities and constraints. This skill allows for structured, non-executing planning sessions to guide implementation through detailed markdown documentation.

## Facts
- The 'plan' skill is used to create markdown plans in the .hermes/plans/ directory.
- Plans must follow a specific format: Goal, Context, Proposed approach, Step-by-step plan, Files to change, Tests/validation, and Risks/tradeoffs.
- File naming convention: .hermes/plans/YYYY-MM-DD_HHMMSS-<slug>.md
- Core principle: Plans should be granular, with tasks designed to take 2-5 minutes of focused work.
- Planning mode prohibits code implementation, file editing (except the plan), or mutating terminal commands.

## Concepts
- plan-mode
- subagent-driven-development
- test-driven-development
- implementation planning

## Files
- `.hermes/plans/`

_Importance: 5 · Confidence: 1_
