---
type: file_write
title: Created Carlton Crafted password reset library (PHP)
description: Shared forgot/reset password helper with hardened token, TTL, and rate-limit handling
resource: agentmemory://observation/obs_mxoqxa4v_c84c1980f9cd
tags: ["password reset token hashing", "CSPRNG tokens", "account enumeration prevention", "rate limiting", "session revocation", "PHP authentication library", "重置密码令牌", "file_write"]
timestamp: 2026-12-15T13:37:18.223911+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 8
confidence: 1
---
# Summary

Added a new PHP password-reset library that centralizes forgot/reset password logic for Carlton Crafted while delegating admin config/data paths to admin-lib.php. It enforces hashed single-use tokens, bounded TTL, generic responses to prevent enumeration, submitted-value throttling, and session revocation on reset. This is the core security component of the auth reset flow.

## Facts
- File defines library used by /auth/forgot-password.php and /auth/reset-password.php
- Requires /admin/admin-lib.php for cc_admin_config_path() and cc_admin_data_dir(); never re-literal /alpha/sites/cc-admin
- Blocks direct HTTP access via SCRIPT_FILENAME realpath check returning 403
- Tokens: 32 CSPRNG bytes (base64url, 43 chars); only SHA-256 hash persisted, plaintext never written or logged
- TTL constants: CC_AUTH_TOKEN_TTL_DEFAULT=1800, MIN=1800, MAX=3600, overridable via env CC_RESET_TOKEN_TTL (clamped)
- CC_AUTH_TOKEN_BYTES=32; CC_AUTH_PASSWORD_MIN=12 mirrors /admin/password.php
- Rate limits: window 900s; forgot-password 5/IP, 3/email; reset-password 10/IP
- forgot-password always returns generic 200 with CC_AUTH_GENERIC_MESSAGE to prevent account enumeration
- Rate-limit keys use submitted values only so 429 cannot reveal account existence
- Reset clears all outstanding tokens for user and revokes sessions via cc_admin_revoke_sessions() in admin-lib.php
- Single admin account resolved by cc_auth_admin_account(); email from config 'email', then env CC_ADMIN_EMAIL, then CC_AUTH_DEFAULT_EMAIL='admin@carltontc.com' (ticket typo .con corrected)
- cc_auth_find_user_by_email() lowercases/validates with FILTER_VALIDATE_EMAIL and returns consistent shape or null
- Request input layer accepts JSON bodies (content truncated)

## Concepts
- password reset token hashing
- CSPRNG tokens
- account enumeration prevention
- rate limiting
- session revocation
- PHP authentication library
- 重置密码令牌

## Files
- `/auth/forgot-password.php`
- `/auth/reset-password.php`
- `/admin/admin-lib.php`
- `/admin/password.php`

_Importance: 8 · Confidence: 1_
