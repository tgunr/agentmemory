---
type: file_write
title: Create auth/reset-password.php endpoint
description: POST endpoint for password reset using auth-lib.php
resource: agentmemory://observation/obs_mxoqx9yh_e904ff6b02b2
tags: ["PHP password reset endpoint", "auth-lib.php helper functions", "HTTP status codes 400/405/429", "security headers (no-store, nosniff, no-referrer)", "token validation no echo/log", "file_write"]
timestamp: 2026-12-15T13:37:17.993234+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 6
confidence: 1
---
# Summary

Created the PHP password reset endpoint in the auth directory, which handles POST requests, validates through shared cc_auth_* helper functions in auth-lib.php, and returns JSON responses with appropriate HTTP status codes. Security headers are set to prevent caching and token leakage. The implementation relies on auth-lib.php for token validation, expiry, reuse detection, and password strength logic.

## Facts
- File written to /Users/davec/.hermes/kanban/workspaces/t_895d5f81/auth/reset-password.php (1102 bytes)
- Endpoint expects POST JSON: token, newPassword, confirmPassword; returns 200 on success
- 400 for invalid/expired/reused token or weak password; 429 when throttled; 405 for non-POST with Allow: POST header
- Delegates to cc_auth_reset_password(token, newPassword, confirmPassword|null, REMOTE_ADDR) after cc_auth_read_input()
- Accepts field aliases: newPassword/new_password/password and confirmPassword/confirm_password/confirm
- Sets JSON Content-Type, Cache-Control no-store, X-Content-Type-Options: nosniff, Referrer-Policy: no-referrer
- Token is never echoed or logged
- Lint skipped (no PHP linter); write verified

## Concepts
- PHP password reset endpoint
- auth-lib.php helper functions
- HTTP status codes 400/405/429
- security headers (no-store, nosniff, no-referrer)
- token validation no echo/log

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_895d5f81/auth/reset-password.php`

_Importance: 6 · Confidence: 1_
