---
type: Observation
title: Loaded systematic-debugging skill: 4-phase root cause debugging
description: Skill view for systematic-debugging v1.1.0, adapted from obra/superpowers (Hermes Agent, MIT)
resource: agentmemory://observation/obs_mx90mfbz_fc26a4835507
tags: ["systematic debugging", "root cause analysis", "debugging phases", "reproduction of bugs", "git diff and recent commits inspection", "diagnostic instrumentation", "observation"]
timestamp: 2026-12-04T13:24:29.087168+00:00
source: agentmemory
session_id: 20261204_072416_cf42d2
importance: 2
confidence: 1
---
# Summary

The agent loaded the systematic-debugging skill to guide a debugging session. It establishes a strict four-phase workflow where root cause must be established before any fix is proposed. This matters because the skill will constrain how subsequent debugging steps are performed.

## Facts
- Skill defines an Iron Law: NO FIXES WITHOUT ROOT CAUSE INVESTIGATION FIRST; Phase 1 must be completed before proposing any fix.
- Four phases: Phase 1 Root Cause Investigation (read errors/stack traces, reproduce consistently, check recent changes via git log/git diff, add diagnostic instrumentation across component boundaries in multi-component systems), followed by phases for hypothesizing/testing and fixing (content truncated in output).
- Recommended tools: read_file on source files, search_files to locate error strings, terminal to run failing tests (e.g. pytest tests/test_module.py::test_name -v, --tb=long) and git commands (git log --oneline -10, git diff, git log -p --follow).
- Tags: debugging, troubleshooting, problem-solving, root-cause, investigation; related skills: test-driven-development, plan, subagent-driven-development.
- Intended for any technical issue: test failures, production bugs, unexpected behavior, performance problems, build failures, integration issues; also under time pressure or after repeated failed fixes.

## Concepts
- systematic debugging
- root cause analysis
- debugging phases
- reproduction of bugs
- git diff and recent commits inspection
- diagnostic instrumentation

_Importance: 2 · Confidence: 1_
