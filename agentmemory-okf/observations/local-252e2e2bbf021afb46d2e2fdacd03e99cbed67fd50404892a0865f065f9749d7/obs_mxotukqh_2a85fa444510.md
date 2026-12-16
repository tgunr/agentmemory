---
type: FileRead
title: Read password reset page
description: /reset-password/index.php
resource: agentmemory://observation/obs_mxotukqh_2a85fa444510
tags: ["PHP session management", "CSRF protection", "Token-based authentication", "POST/Redirect/GET pattern", "fileread"]
timestamp: 2026-12-15T14:59:10.841450+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The file contains the logic for the password reset user interface. It handles token extraction from the URL, session storage for security, and communicates with a backend API to finalize the password change.

## Facts
- The page uses a GET request with a token in the query string to initialize a session-based token.
- After the initial GET, it redirects to a tokenless URL to prevent the token from appearing in subsequent POST requests or browser history.
- POST requests use the token stored in $_SESSION['cc_reset_token'] to call the /auth/reset-password API.
- Requires admin libraries: admin-lib.php, admin-ui.php, and reset-password-lib.php.
- Implements CSRF protection via cc_admin_csrf_check().

## Concepts
- PHP session management
- CSRF protection
- Token-based authentication
- POST/Redirect/GET pattern

## Files
- `/Volumes/alpha/sites/cc/reset-password/index.php`

_Importance: 4 · Confidence: 1_
