---
type: FileRead
title: Read hermes_constants.py home directory functions
description: Lines 201-276 of /Users/davec/.hermes/hermes-agent/hermes_constants.py
resource: agentmemory://observation/obs_mugbqqye_deadef0e29f6
tags: ["Hermes home directory resolution", "profile root validation", "memoized path computation", "Hermes home markers", "fileread"]
timestamp: 2026-09-25T02:11:02.768305+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

Read lines 201-276 of hermes_constants.py revealing Hermes home directory resolution logic, including routing home selection, runtime directory constants, memoized default root computation, deleted profile tombstones, home marker files, and profile root validation. This establishes the core path resolution semantics used across profile operations.

## Facts
- get_routing_process_hermes_home() returns pinned home or falls back to get_process_hermes_home()
- LOCAL_RUNTIME_ROOT_DIRS = frozenset({"models", "runtimes", "node"}) shared by backup exclude and clone-all skip lists
- get_default_hermes_root() memoizes on (native home, expanded HERMES_HOME) saving ~80us/call at 31+ sites
- _DELETED_PROFILES_DIR = ".deleted" lives beside profile dir; _HERMES_HOME_MARKERS = ("config.yaml", ".env", "state.db")
- _is_hermes_profiles_root() validates classic ~/.hermes layout, marker files, tombstone dir, or default root equivalence
- named_profile_home() requires non-dot profile name and verified Hermes profiles root parent

## Concepts
- Hermes home directory resolution
- profile root validation
- memoized path computation
- Hermes home markers

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
