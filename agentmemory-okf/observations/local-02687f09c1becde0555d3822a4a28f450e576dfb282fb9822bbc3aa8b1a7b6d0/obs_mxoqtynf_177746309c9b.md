---
type: decision
title: System architecture for Carlton Crafted auth API
description: Grounding context for password reset implementation
resource: agentmemory://observation/obs_mxoqtynf_177746309c9b
tags: ["password reset flow", "token-based authentication", "security through webroot isolation", "PHP 8.4", "decision"]
timestamp: 2026-12-15T13:34:43.371754+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 8
confidence: 1
---
# Summary

Established the architectural blueprint for the new password reset API. Defined the file locations for the new auth library, token storage (outside webroot), and the relationship between the API, UI, and email components.

## Facts
- Existing admin system uses /alpha/sites/cc/admin/ with shared lib in admin-lib.php
- Credentials stored in /alpha/sites/cc-admin/config.php (outside webroot)
- New API will use /alpha/sites/cc/auth/ directory and auth/auth-lib.php
- Token storage: /alpha/sites/cc-admin/reset-tokens.json (hashed tokens only)
- Endpoints: POST /auth/forgot-password and POST /auth/reset-password
- PHP environment: 8.4.27, Apache, mod_rewrite enabled, Postfix mailer available

## Concepts
- password reset flow
- token-based authentication
- security through webroot isolation
- PHP 8.4

## Files
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc-admin/config.php`
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc-admin/reset-tokens.json`

_Importance: 8 · Confidence: 1_
