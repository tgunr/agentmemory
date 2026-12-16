---
type: FileRead
title: Read Project README
description: /Volumes/alpha/sites/cc-admin/README.md
resource: agentmemory://observation/obs_mxoqd73h_6f0ddaa528b2
tags: ["PHP session security", "CSRF protection", "Out-of-webroot configuration", "Plugin architecture", "Audit logging", "fileread"]
timestamp: 2026-12-15T13:21:41.165809+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 6
confidence: 1
---
# Summary

The README provides the architectural overview of the Carlton Crafted site admin system. It outlines the separation between web-served code and secure configuration/data files, the authentication flow, and the mechanism for extending the admin Edit menu.

## Facts
- Admin code is web-served from /alpha/sites/cc/admin/.
- Sensitive configs (credentials, marks, audit logs) are stored outside webroot in /alpha/sites/cc-admin/.
- Initial password is located at /root/cc-admin-initial-password.txt on pve.
- Authentication includes CSRF protection, session regeneration, and IP lockout after 5 failed attempts.
- The "Edit menu" is injected into PHP pages via cc_admin_edit_bar() and loaded via edit-bar.js for static pages.
- New section handlers should be added to /admin/ and registered in cc_admin_section_menu() within admin-lib.php.

## Concepts
- PHP session security
- CSRF protection
- Out-of-webroot configuration
- Plugin architecture
- Audit logging

## Files
- `/Volumes/alpha/sites/cc-admin/README.md`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/admin/edit-bar.js`

_Importance: 6 · Confidence: 1_
