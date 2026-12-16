---
type: file_edit
title: Refactor auth audit logging storage directory
description: Decoupling auth data from admin data
resource: agentmemory://observation/obs_mxora9rg_c3cd25090245
tags: ["PHP environment variables", "Directory decoupling", "Audit logging", "Security best practices", "file_edit"]
timestamp: 2026-12-15T13:47:24.268082+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 6
confidence: 1
---
# Summary

The authentication library was modified to use a dedicated directory for auth-related data (tokens, throttle counters, audit logs). This separation allows for easier testing via environment variables and improved security by isolating auth logs from admin logs.

## Facts
- Introduced cc_auth_data_dir() function to manage authentication-specific storage.
- cc_auth_data_dir() defaults to cc_admin_data_dir() but can be overridden via CC_AUTH_DATA_DIR environment variable.
- Updated cc_auth_audit() to use the new cc_auth_data_dir() instead of cc_admin_data_dir().
- Storage directory is intended to be outside the webroot for security.

## Concepts
- PHP environment variables
- Directory decoupling
- Audit logging
- Security best practices

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_895d5f81/auth/auth-lib.php`

_Importance: 6 · Confidence: 1_
