---
type: discovery
title: Viewed systematic-debugging skill
description: 4-phase root cause debugging methodology skill loaded
resource: agentmemory://observation/obs_muck44je_beb9fb500b1c
tags: ["systematic debugging", "root cause analysis", "debugging methodology", "discovery"]
timestamp: 2026-09-22T10:54:19.128328+00:00
source: agentmemory
session_id: 20260922_042959_d0b913
importance: 3
confidence: 1
---
# Summary

The skill_view tool returned the systematic-debugging skill, which prescribes a four-phase root-cause-first debugging process and forbids proposing fixes before completing Phase 1. The returned content detailed Phase 1 steps (reading errors, reproducing, checking git changes, instrumenting component boundaries, tracing data flow upstream) but was truncated before showing subsequent phases.

## Facts
- Skill "systematic-debugging" v1.1.0 loaded successfully from Hermes Agent (adapted from obra/superpowers), MIT license, platforms linux/macOS/windows
- Core principle: ALWAYS find root cause before attempting fixes; NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST
- Four phases required in order; Phase 1 (Root Cause Investigation) includes: read error messages carefully, reproduce consistently, check recent changes, gather evidence in multi-component systems, trace data flow upstream
- Tags: debugging, troubleshooting, problem-solving, root-cause, investigation
- Related skills: test-driven-development, plan, subagent-driven-development
- Content was truncated before later phases were shown

## Concepts
- systematic debugging
- root cause analysis
- debugging methodology

_Importance: 3 · Confidence: 1_
