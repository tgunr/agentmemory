---
type: file_edit
title: Update README.md with configuration and security details
description: Adding environment variable context and opcache invalidation notes
resource: agentmemory://observation/obs_mxoun1f6_3da11f5b7c08
tags: ["sandboxing", "opcache invalidation", "environment variables", "password hashing", "file_edit"]
timestamp: 2026-12-15T15:21:18.834905+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The README was updated to provide more comprehensive documentation regarding the sandboxing capabilities of the environment variables and the mechanism used to invalidate opcache during password resets.

## Facts
- Token, throttle, and audit data are located in `/alpha/sites/cc-admin/`
- Environment variables `CC_AUTH_DATA_DIR`, `CC_ADMIN_DATA_DIR`, `CC_ADMIN_CONFIG`, and `CC_PUBLIC_BASE_URL` enable full sandboxing
- Writing a new password hash triggers `opcache_invalidate()` on the config file to prevent stale credentials due to `opcache.revalidate_freq`

## Concepts
- sandboxing
- opcache invalidation
- environment variables
- password hashing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5/README.md`

_Importance: 4 · Confidence: 1_
