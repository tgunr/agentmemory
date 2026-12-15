---
type: CommandRun
title: Verify classify script configuration path
description: Testing environment variable isolation and CONFIG_PATH resolution
resource: agentmemory://observation/obs_mt4mxwcx_0dcbd78bfd59
tags: ["environment variable isolation", "configuration path resolution", "default fallback logic", "commandrun"]
timestamp: 2026-08-22T17:11:35.694909+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 4
confidence: 1
---
# Summary

The command tests the 'apply_classify' module by running it in a clean environment without HERMES_HOME. It confirms that the script correctly falls back to a default configuration path in the user's home directory.

## Facts
- Current HERMES_HOME is set to /Users/davec/.hermes/profiles/develop
- When HERMES_HOME is unset, CONFIG_PATH defaults to /Users/davec/.hermes/config.yaml
- The resolved CONFIG_PATH exists on the filesystem

## Concepts
- environment variable isolation
- configuration path resolution
- default fallback logic

## Files
- `~/.hermes/config.yaml`
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
