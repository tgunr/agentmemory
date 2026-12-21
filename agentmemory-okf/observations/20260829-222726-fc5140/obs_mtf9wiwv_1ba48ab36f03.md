---
type: FileRead
title: Read profile path management functions in profiles.py
description: Lines 276-315 of hermes_cli/profiles.py
resource: agentmemory://observation/obs_mtf9wiwv_1ba48ab36f03
tags: ["profile path management", "hermes home directory configuration", "Docker custom deployment paths", "fileread"]
timestamp: 2026-08-30T03:52:04.538482+00:00
source: agentmemory
session_id: 20260829_222726_fc5140
importance: 4
confidence: 1
---
# Summary

Read lines 276-315 of profiles.py revealing path helper functions for profile storage, active profile tracking, and wrapper script directory. The code distinguishes between the default hermes home and the current profile-specific HERMES_HOME, ensuring profiles persist correctly in Docker/custom deployments.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py
- File has 2560 total lines, 102763 bytes
- _get_profiles_root() returns profiles directory anchored to hermes root, not current HERMES_HOME
- Profiles root returns _get_default_hermes_home() / "profiles"
- _get_default_hermes_home() imports get_default_hermes_root from hermes_constants
- _get_active_profile_path() returns default hermes home / "active_profile"
- _get_wrapper_dir() returns Path.home() / ".local" / "bin"
- Read was truncated at line 315, hint suggests continuing at offset=316

## Concepts
- profile path management
- hermes home directory configuration
- Docker custom deployment paths

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/profiles.py`

_Importance: 4 · Confidence: 1_
