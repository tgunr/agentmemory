---
type: Search
title: Found orchestrator_profile config default in config_defaults.py
description: Pattern search for profile-related settings in hermes CLI config defaults
resource: agentmemory://observation/obs_mtf9uihe_aa3f23dbef5a
tags: ["configuration defaults", "orchestrator profile", "profile fallback", "hermes CLI config", "search"]
timestamp: 2026-08-30T03:50:30.671758+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A file search was run in config_defaults.py to locate profile-related configuration patterns. The search surfaced the orchestrator_profile setting with an empty string default and its documentation explaining fallback behavior for unmatched child task assignees.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py for pattern matching active/resolve/HERMES_PROFILE/orchestrator_profile/profile_dir
- Found "orchestrator_profile": "" at line 2792, defaulting to empty string
- Lines 2789-2795 document that orchestrator_profile controls where child tasks land when no assignee matches an installed profile, falling back to default profile
- Total match count: 7 across results

## Concepts
- configuration defaults
- orchestrator profile
- profile fallback
- hermes CLI config

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config_defaults.py`

_Importance: 4 · Confidence: 1_
