---
type: file_edit
title: Correct auth throttle path directory
description: Updating auth-lib.php to use auth data directory instead of admin directory
resource: agentmemory://observation/obs_mxoraa23_1204f0a1217f
tags: ["PHP", "authentication throttling", "directory structure", "file_edit"]
timestamp: 2026-12-15T13:47:24.651357+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 6
confidence: 1
---
# Summary

The function cc_auth_throttle_path was incorrectly referencing the admin data directory. It has been patched to use the correct authentication data directory to ensure throttle files are stored in the appropriate location.

## Facts
- Changed cc_auth_throttle_path return value from cc_admin_data_dir() to cc_auth_data_dir()
- The path targets '/reset-throttle.json'
- The edit corrects a directory mismatch for authentication throttling storage

## Concepts
- PHP
- authentication throttling
- directory structure

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_895d5f81/auth/auth-lib.php`

_Importance: 6 · Confidence: 1_
