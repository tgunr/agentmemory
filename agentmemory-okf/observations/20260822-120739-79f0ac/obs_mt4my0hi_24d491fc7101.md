---
type: CommandRun
title: Commit fix for HERMES_HOME in apply_classify.py
description: Git commit to resolve configuration path hardcoding issue
resource: agentmemory://observation/obs_mt4my0hi_24d491fc7101
tags: ["environment variable", "configuration management", "profile isolation", "HERMES_HOME", "commandrun"]
timestamp: 2026-08-22T17:11:41.044555+00:00
source: agentmemory
session_id: 20260822_120739_79f0ac
importance: 6
confidence: 1
---
# Summary

The user committed a fix to ensure the classification script respects the HERMES_HOME environment variable. This prevents cross-profile configuration contamination by allowing the script to target the correct profile-specific configuration file.

## Facts
- The script skills/autonomous-ai-agents/classify/scripts/apply_classify.py was updated to use HERMES_HOME instead of a hardcoded Path.home()/.hermes/config.yaml
- This change prevents accidental modification of the DEFAULT profile when working with named profiles (develop, ai, cc, etc.)
- The logic now resolves CONFIG_PATH from HERMES_HOME with a fallback to ~/.hermes
- Commit hash: f4e4907

## Concepts
- environment variable
- configuration management
- profile isolation
- HERMES_HOME

## Files
- `~/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 6 · Confidence: 1_
