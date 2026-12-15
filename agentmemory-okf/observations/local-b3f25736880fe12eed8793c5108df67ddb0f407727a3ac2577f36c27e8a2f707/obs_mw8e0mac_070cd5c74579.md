---
type: Error
title: Patch failed due to escape-drift
description: Failed attempt to update fix_cp857_names.py using patch tool
resource: agentmemory://observation/obs_mw8e0mac_070cd5c74579
tags: ["string escaping", "unicode replacement character", "cp857 encoding", "patch drift", "error"]
timestamp: 2026-11-08T22:11:57.776809+00:00
source: agentmemory
session_id: local-b3f25736880fe12eed8793c5108df67ddb0f407727a3ac2577f36c27e8a2f707
importance: 4
confidence: 1
---
# Summary

An attempt to implement manual name repairs in fix_cp857_names.py failed because the patch tool detected an inconsistency in how backslashes are escaped in the search/replace strings. This prevents the update from being applied safely.

## Facts
- The patch attempted to add a loop iterating over MANUAL.items() to the convert function
- The error "Escape-drift detected" indicates a mismatch in backslash escaping between the provided old_string and the actual file content
- The target file contains unicode replacement characters (\ufffd)

## Concepts
- string escaping
- unicode replacement character
- cp857 encoding
- patch drift

## Files
- `/Users/davec/.hermes/cache/scratch/fix_cp857_names.py`

_Importance: 4 · Confidence: 1_
