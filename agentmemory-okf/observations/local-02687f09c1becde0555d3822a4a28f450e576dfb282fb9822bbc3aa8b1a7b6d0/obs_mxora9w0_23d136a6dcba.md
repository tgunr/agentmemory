---
type: file_edit
title: Update auth token store path
description: Correcting directory function in auth-lib.php
resource: agentmemory://observation/obs_mxora9w0_23d136a6dcba
tags: ["PHP auth library", "directory path management", "token storage", "file_edit"]
timestamp: 2026-12-15T13:47:24.432353+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 6
confidence: 1
---
# Summary

The tool patched auth-lib.php to ensure the authentication token store uses the correct data directory. Previously, it was incorrectly pointing to the admin data directory.

## Facts
- Changed cc_auth_store_path to use cc_auth_data_dir() instead of cc_admin_data_dir()
- The target file is /Users/davec/.hermes/kanban/workspaces/t_895d5f81/auth/auth-lib.php
- The file manages the path for reset-tokens.json

## Concepts
- PHP auth library
- directory path management
- token storage

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_895d5f81/auth/auth-lib.php`

_Importance: 6 · Confidence: 1_
