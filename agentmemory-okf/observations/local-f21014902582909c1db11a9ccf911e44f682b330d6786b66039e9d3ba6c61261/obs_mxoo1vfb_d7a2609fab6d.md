---
type: FileRead
title: Read admin-lib.php
description: Exploring the core administration library
resource: agentmemory://observation/obs_mxoo1vfb_d7a2609fab6d
tags: ["PHP session hardening", "secure configuration management", "webroot security", "PHP bootstrap", "fileread"]
timestamp: 2026-12-15T12:16:53.591988+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 6
confidence: 1
---
# Summary

I read the content of admin-lib.php to understand how the administration module handles configuration, security, and session bootstrapping. This reveals the pathing strategy for sensitive credentials and the mechanism for determining admin authorization.

## Facts
- The library contains helper functions for admin authentication, configuration, and directory management.
- Primary configuration is expected at /alpha/sites/cc-admin/config.php, outside the webroot.
- The library implements a security guard to refuse direct web access via SCRIPT_FILENAME check.
- Session management uses hardened cookie parameters (Secure, HttpOnly, SameSite=Lax).
- Admin user state is namespaced in the session as cc_admin_user.

## Concepts
- PHP session hardening
- secure configuration management
- webroot security
- PHP bootstrap

## Files
- `work/admin-lib.php`

_Importance: 6 · Confidence: 1_
