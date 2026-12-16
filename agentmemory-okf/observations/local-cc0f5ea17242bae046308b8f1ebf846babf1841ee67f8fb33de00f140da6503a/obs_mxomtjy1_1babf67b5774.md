---
type: FileRead
title: Read Carlton Crafted admin library
description: Examining the core bootstrap and security logic for the admin dashboard
resource: agentmemory://observation/obs_mxomtjy1_1babf67b5774
tags: ["PHP session management", "Security hardening", "CSRF protection", "Configuration management", "Webroot isolation", "fileread"]
timestamp: 2026-12-15T11:42:25.849596+00:00
source: agentmemory
session_id: local-cc0f5ea17242bae046308b8f1ebf846babf1841ee67f8fb33de00f140da6503a
importance: 7
confidence: 1
---
# Summary

The user read the core PHP administration library which handles bootstrapping, configuration loading, session management, and security redirects. This file serves as the foundational dependency for all /admin/* routes.

## Facts
- The library implements a multi-layered configuration lookup: environment variable CC_ADMIN_CONFIG, then /alpha/sites/cc-admin/config.php, then a local fallback.
- Security hardening includes setting session cookie parameters (Secure, HttpOnly, SameSite=Lax) and direct file access prevention via SCRIPT_FILENAME check.
- Admin session data is namespaced within the global PHP session using 'cc_admin_*' keys.
- Data and configuration are intended to reside outside the webroot for security.

## Concepts
- PHP session management
- Security hardening
- CSRF protection
- Configuration management
- Webroot isolation

## Files
- `admin/library.php`

_Importance: 7 · Confidence: 1_
