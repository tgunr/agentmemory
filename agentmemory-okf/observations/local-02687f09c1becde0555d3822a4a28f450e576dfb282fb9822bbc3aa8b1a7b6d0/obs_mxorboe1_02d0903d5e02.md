---
type: FileRead
title: Read site admin README
description: /Volumes/alpha/sites/cc-admin/README.md
resource: agentmemory://observation/obs_mxorboe1_02d0903d5e02
tags: ["PHP session management", "CSRF protection", "outside-the-webroot configuration", "admin registry pattern", "audit logging", "fileread"]
timestamp: 2026-12-15T13:48:29.881516+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

The README provides the architectural overview of the Carlton Crafted site administration system. It details file locations, security protocols, the mechanism for the top-pinned edit bar, and the plugin pattern for adding new administrative editing capabilities.

## Facts
- Admin code is located at /alpha/sites/cc/admin/
- Sensitive config and data (marks.json, audit.log, login-attempts.json) are stored outside webroot at /alpha/sites/cc-admin/
- Authentication uses PHP sessions with HttpOnly/Secure/SameSite=Lax and CSRF protection
- Edit menu is injected via PHP function cc_admin_edit_bar() or via edit-bar.js for static pages
- New edit functions are added by creating a handler in /admin/ and registering it in cc_admin_section_menu() within admin-lib.php

## Concepts
- PHP session management
- CSRF protection
- outside-the-webroot configuration
- admin registry pattern
- audit logging

## Files
- `/Volumes/alpha/sites/cc-admin/README.md`
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/admin/edit-bar.js`

_Importance: 5 · Confidence: 1_
