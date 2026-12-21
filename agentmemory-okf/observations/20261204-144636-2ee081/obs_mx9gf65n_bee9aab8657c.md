---
type: discovery
title: Loaded systematic-debugging skill (4-phase root cause debugging)
description: Skill view of systematic-debugging v1.1.0 via skill_view, no errors
resource: agentmemory://observation/obs_mx9gf65n_bee9aab8657c
tags: ["systematic debugging", "root cause analysis", "4-phase debugging process", "reproduction of failing tests", "git diff and commit inspection", "diagnostic instrumentation in multi-component systems", "discovery"]
timestamp: 2026-12-04T20:46:44.459172+00:00
source: agentmemory
session_id: 20261204_144636_2ee081
importance: 3
confidence: 1
---
# Summary

The agent loaded the systematic-debugging skill to guide a debugging session. The skill enforces a strict order: investigate root cause across error reading, reproduction, recent changes, and multi-component instrumentation before proposing any fix. This matters because random quick fixes risk masking underlying issues and creating new bugs.

## Facts
- Skill name: systematic-debugging, version 1.1.0, author Hermes Agent adapted from obra/superpowers, license MIT, platforms linux/macos/windows.
- Core principle: ALWAYS find root cause before fixing; symptom fixes are failure. Iron law: "NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST".
- Four phases that must be completed in order: Phase 1 Root Cause Investigation, then phases covering hypothesis/explanation and fix/verification.
- Phase 1 steps: read error messages and stack traces fully (line numbers, paths, codes); reproduce consistently using terminal (e.g., pytest tests/test_module.py::test_name -v, --tb=long); check recent changes via git log --oneline -10, git diff, git log -p --follow; for multi-component systems add diagnostic instrumentation at each boundary (log data in/out, env/config propagation, state per layer).
- Use for any technical issue: test failures, production bugs, unexpected behavior, performance problems, build failures, integration issues; especially under time pressure or after failed fixes.
- Related skills: test-driven-development, plan, subagent-driven-development. Tags: debugging, troubleshooting, problem-solving, root-cause, investigation.

## Concepts
- systematic debugging
- root cause analysis
- 4-phase debugging process
- reproduction of failing tests
- git diff and commit inspection
- diagnostic instrumentation in multi-component systems

_Importance: 3 · Confidence: 1_
