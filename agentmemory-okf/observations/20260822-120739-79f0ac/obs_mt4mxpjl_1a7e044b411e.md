---
type: CommandRun
title: Verify apply_classify.py behavior across profiles
description: Dry-run comparison between default and develop HERMES_HOME profiles
resource: agentmemory://observation/obs_mt4mxpjl_1a7e044b411e
tags: ["dry-run", "profile management", "tool configuration", "HERMES_HOME", "commandrun"]
timestamp: 2026-08-22T17:11:26.862896+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 5
confidence: 1
---
# Summary

The user executed a dry-run of the classification script to compare the impact of the tool enablement flag across different HERMES_HOME profiles. Both the default and the develop profiles show identical planned changes, disabling a wide range of existing tools.

## Facts
- Ran apply_classify.py with --enable BetterTouchTool and --dry-run
- Default profile (no HERMES_HOME) planned to disable several tools including agentmemory, git, and brave-search
- Develop profile (HERMES_HOME=~/.hermes/profiles/develop) planned the exact same set of tool disables

## Concepts
- dry-run
- profile management
- tool configuration
- HERMES_HOME

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 5 · Confidence: 1_
