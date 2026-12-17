---
type: CommandRun
title: Search for session and authentication logic
description: Investigating session management in admin-lib.php and marks.php
resource: agentmemory://observation/obs_mxqjqv40_e3b882f68799
tags: ["PHP session management", "session namespacing", "CSRF protection", "authentication middleware", "commandrun"]
timestamp: 2026-12-16T19:51:53.856904+00:00
source: agentmemory
session_id: local-66587c1c59a16005d91660dcbac0d0e923424ede51b7fd70d22e084eaedcc328
importance: 5
confidence: 1
---
# Summary

The user ran grep commands to audit how sessions and authentication are handled in the admin directory. The output reveals that admin authentication is namespaced within the global PHP session to avoid interfering with other site visitor sessions.

## Facts
- Admin sessions use namespaced keys starting with 'cc_admin_*'
- Admin session state is managed via $_SESSION['cc_admin_user'] and $_SESSION['cc_admin_csrf']
- cc_admin_revoke_sessions() function exists to invalidate admin sessions by targeting the session store
- marks.php requires admin-lib.php and enforces login via cc_admin_require_login()

## Concepts
- PHP session management
- session namespacing
- CSRF protection
- authentication middleware

## Files
- `/Volumes/alpha/sites/cc/admin/admin-lib.php`
- `/Volumes/alpha/sites/cc/admin/marks.php`

_Importance: 5 · Confidence: 1_
