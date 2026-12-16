---
type: discovery
title: Remote directory structure exploration
description: SSH listing of authentication and admin site directories
resource: agentmemory://observation/obs_mxormoxd_ac1dded67baa
tags: ["PHP file structure", "web server file permissions", "authentication modules", "admin dashboard architecture", "discovery"]
timestamp: 2026-12-15T13:57:03.793281+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user executed a remote SSH command to list file contents across three critical directories: the authentication module, the admin configuration site, and the admin user interface. This reveals the application's file structure, including PHP libraries, JSON state files, and JavaScript assets.

## Facts
- Authentication files located in /alpha/sites/cc/auth/
- Admin configuration and logs located in /alpha/sites/cc-admin/
- Admin UI and core logic located in /alpha/sites/cc/admin/
- Files are owned by www-data user

## Concepts
- PHP file structure
- web server file permissions
- authentication modules
- admin dashboard architecture

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc-admin/config.php`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/admin/admin-ui.php`

_Importance: 5 · Confidence: 1_
