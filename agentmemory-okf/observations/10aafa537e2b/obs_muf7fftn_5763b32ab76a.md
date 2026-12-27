---
type: discovery
title: Git hooks configuration inspection in hermes-agent submodule
description: Investigated active hooks and hooksPath in .hermes/hermes-agent
resource: agentmemory://observation/obs_muf7fftn_5763b32ab76a
tags: ["git hooks", "pre-commit", "pre-push", "git submodule", "discovery"]
timestamp: 2026-09-24T07:22:30.486909+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 5
confidence: 1
---
# Summary

A terminal command inspected the git hooks setup for the hermes-agent submodule. It found that pre-commit and pre-push hooks are installed and executable, while core.hooksPath is unset. This matters because the observation came from a post_tool_call hook, suggesting the AI agent's own operations may be subject to these repository git hooks.

## Facts
- gitdir resolves to /Users/davec/.hermes/.git/modules/hermes-agent, indicating hermes-agent is a git submodule
- Active (non-sample, executable) hooks present: pre-commit and pre-push
- core.hooksPath is not configured (empty output)

## Concepts
- git hooks
- pre-commit
- pre-push
- git submodule

## Files
- `/Users/davec/.hermes/hermes-agent/.git`
- `/Users/davec/.hermes/.git/modules/hermes-agent/hooks/`

_Importance: 5 · Confidence: 1_
