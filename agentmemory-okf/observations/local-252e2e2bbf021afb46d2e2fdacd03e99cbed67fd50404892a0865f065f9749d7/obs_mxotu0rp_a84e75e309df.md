---
type: FileRead
title: Read admin-lib.php
description: Examining the core administration library for Carlton Crafted
resource: agentmemory://observation/obs_mxotu0rp_a84e75e309df
tags: ["PHP session management", "webroot security", "hardened cookies", "environment-based configuration", "fileread"]
timestamp: 2026-12-15T14:58:44.965899+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 6
confidence: 1
---
# Summary

The user read the core administration library to understand how the system handles configuration, security, and session management. This file serves as the central hub for admin-related logic across the site.

## Facts
- The library implements security guards to prevent direct web access via SCRIPT_FILENAME check.
- Primary configuration is located outside the webroot at /alpha/sites/cc-admin/config.php.
- Session management uses hardened cookie parameters (HttpOnly, SameSite=Lax, Secure if HTTPS).
- Admin sessions are namespaced within the PHP session using 'cc_admin_*' prefixing logic (implied by bootstrap notes).
- The library provides utility functions: cc_admin_docroot, cc_admin_is_https, cc_admin_bootstrap, cc_admin_config, and cc_admin_is_admin.

## Concepts
- PHP session management
- webroot security
- hardened cookies
- environment-based configuration

## Files
- `/Volumes/alpha/sites/cc/admin/admin-lib.php`

_Importance: 6 · Confidence: 1_
