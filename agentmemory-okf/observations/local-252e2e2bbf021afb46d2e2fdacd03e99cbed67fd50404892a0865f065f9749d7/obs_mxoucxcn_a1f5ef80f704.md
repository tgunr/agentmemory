---
type: file_edit
title: Add environment override for admin data directory
description: Updating admin-lib.php to support CC_ADMIN_DATA_DIR
resource: agentmemory://observation/obs_mxoucxcn_a1f5ef80f704
tags: ["environment variable override", "PHP configuration", "data directory management", "file_edit"]
timestamp: 2026-12-15T15:13:26.999578+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

Modified the admin library to allow an environment variable to control the data directory. This prevents test runs from polluting live audit logs and other critical admin data stores.

## Facts
- Added support for 'CC_ADMIN_DATA_DIR' environment variable in cc_admin_data_dir() function.
- The override allows redirecting audit logs, login-attempt counters, and reset token stores for tests or alternate deployments.
- The function maintains existing fallback logic: checking '/alpha/sites/cc-admin' then falling back to '__DIR__ . /../admin-data'.

## Concepts
- environment variable override
- PHP configuration
- data directory management

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5/admin-lib.php`

_Importance: 5 · Confidence: 1_
