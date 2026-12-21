---
type: Search
title: Profile functions located in profiles.py
description: Searched HERMES CLI profiles.py for active profile helpers
resource: agentmemory://observation/obs_mtf9vi4p_faef8ce28f54
tags: ["profile configuration resolution", "HERMES_HOME environment variable", "search"]
timestamp: 2026-08-30T03:51:16.868496+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

A search_files call located profile management functions in profiles.py. The key result is get_active_profile_name at line 2030, which derives the active profile name from the HERMES_HOME environment variable. This establishes where profile resolution logic lives in the Hermes CLI codebase.

## Facts
- Searched /Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py for profile-related function definitions
- Found def get_active_profile_name() -> str: at line 2030, which infers current profile name from HERMES_HOME
- Search returned 5 total matches in the target file

## Concepts
- profile configuration resolution
- HERMES_HOME environment variable

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py`

_Importance: 4 · Confidence: 1_
