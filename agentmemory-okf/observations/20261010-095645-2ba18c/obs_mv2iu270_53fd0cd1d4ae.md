---
type: Search
title: Search located Jev compactor module references across evals codebase
description: post_tool_call hook after searching *.py for openrouter_asker|JevCompactor|JevOptions|jev_arm|from evals
resource: agentmemory://observation/obs_mv2iu270_53fd0cd1d4ae
tags: ["JevCompactor", "JevOptions", "openrouter_asker", "evals compaction pipeline", "search"]
timestamp: 2026-10-10T15:00:30.487359+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 5
confidence: 1
---
# Summary

A file content search for Jev compactor and OpenRouter asker patterns surfaced the core compaction module jev_arm.py and its consumers. JevCompactor and JevOptions are defined in jev_arm.py and imported by jev_cycles.py and runner.py, while OpenRouter integration is handled by openrouter_asker. The search also revealed a separate forensics package with shared Run imports across several modules.

## Facts
- Search found 30 matches across multiple Python files in /Users/davec/.hermes/hermes-agent
- /Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py defines JevOptions at line 108, openrouter_asker at line 424, and JevCompactor at line 448
- /Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py imports JevCompactor, JevOptions, collect_tool_calls from evals.compaction.jev_arm at line 17
- /Users/davec/.hermes/hermes-agent/evals/compaction/runner.py imports JevCompactor and JevOptions at lines 299-301
- Multiple forensics files (delegation.py, goal_loop.py, tokens.py, tools.py, logcalls.py, common.py) import from evals.postmortem.forensics.common
- jev_arm.py exports JevCompactor, JevOptions, JevUsage, apply_decisions, batch_calls, collect_tool_calls, decide_call, estimate_tokens, fake_asker, openrouter_asker, questions_for

## Concepts
- JevCompactor
- JevOptions
- openrouter_asker
- evals compaction pipeline

## Files
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/scripts/jev_cycles.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/runner.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/policies.py`
- `/Users/davec/.hermes/hermes-agent/evals/postmortem/forensics/common.py`

_Importance: 5 · Confidence: 1_
