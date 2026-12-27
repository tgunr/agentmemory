---
type: FileRead
title: Read hermes_constants.py home/profile management code
description: Lines 101-182+ of Hermes constants module
resource: agentmemory://observation/obs_mugbpuy3_933a512a304d
tags: ["Hermes home/profile directory resolution", "path key caching", "profile fallback warning", "fileread"]
timestamp: 2026-09-25T02:10:21.282791+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read the Hermes constants module containing home/profile directory resolution logic. The file defines get_hermes_home(), hermes_home_key() with a path cache, get_process_hermes_home(), and pin_process_hermes_home() for managing which profile a process serves. This matters because every ToolRegistry lookup depends on current_scope_key(), making the home key cache a performance-critical component.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_constants.py
- get_hermes_home() resolves home via context-local override → HERMES_HOME env var → platform default
- _HOME_KEY_CACHE dict caches resolved home path keys keyed by input path string to avoid syscalls per ToolRegistry lookup
- hermes_home_key() uses strict=False resolve; nonexistent paths are not cached since the answer may change once created
- reset_hermes_home_key_cache() clears the path key cache for tests moving home dirs on disk
- get_process_hermes_home() returns process-level home ignoring task overrides, follows HERMES_HOME live
- pin_process_hermes_home() pins the home this process serves as its own profile for routed-vs-local decisions
- References issue #18594 for subprocess HERMES_HOME passing and #119242 for routed-profile decisions
- _warn_profile_fallback_once() logs to stderr when HERMES_HOME is unset and DEFAULT profile is used

## Concepts
- Hermes home/profile directory resolution
- path key caching
- profile fallback warning

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
