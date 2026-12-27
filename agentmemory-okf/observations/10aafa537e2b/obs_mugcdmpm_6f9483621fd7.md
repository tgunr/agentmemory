---
type: FileRead
title: Read hermes_constants.py profile detection functions
description: Lines 260-289 of /Users/davec/.hermes/hermes-agent/hermes_constants.py
resource: agentmemory://observation/obs_mugcdmpm_6f9483621fd7
tags: ["Python path resolution", "profile home directory detection", "Hermes configuration constants", "fileread"]
timestamp: 2026-09-25T02:28:50.359484+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 3
confidence: 1
---
# Summary

Read lines 260-289 of hermes_constants.py revealing profile home detection logic. The named_profile_home function identifies profile directories under a profiles root, while profile_name_for_home determines the canonical profile id for a given path, explicitly treating the default Hermes root as distinct from a "default" profile id. The read was truncated at line 289 of 1649.

## Facts
- File has 1649 total lines and is 74106 bytes; read showed lines 260-289
- named_profile_home(path) returns <root>/profiles/<name> when path is that home or under it, excluding hidden names and requiring profiles parent to be a real Hermes home
- profile_name_for_home(path) returns canonical profile id owning path, or None; default home basename (.hermes on POSIX, hermes on Windows) is not profile id "default"
- _is_hermes_profiles_root(candidate.parent) is used to validate profiles directory
- Read truncated; hint suggests offset=290 to continue

## Concepts
- Python path resolution
- profile home directory detection
- Hermes configuration constants

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 3 · Confidence: 1_
