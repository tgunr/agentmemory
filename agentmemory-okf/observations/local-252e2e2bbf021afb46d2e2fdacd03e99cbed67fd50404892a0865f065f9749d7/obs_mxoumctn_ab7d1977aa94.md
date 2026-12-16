---
type: CommandRun
title: Search README for auth and reset documentation
description: Searching /alpha/sites/cc-admin/README.md via SSH
resource: agentmemory://observation/obs_mxoumctn_ab7d1977aa94
tags: ["password reset flow", "rate limiting", "SHA-256 token hashing", "PHP auth library", "environment variables", "commandrun"]
timestamp: 2026-12-15T15:20:46.955323+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

The agent executed a grep command over SSH to inspect the CC-Admin documentation. This revealed critical details regarding the authentication flow, password reset mechanics, token storage, and existing test suites.

## Facts
- Password reset API endpoints: POST /auth/forgot-password and POST /auth/reset-password
- Reset tokens are SHA-256 hashed and stored in /alpha/sites/cc-admin/reset-tokens.json
- Token TTL is controlled by CC_RESET_TOKEN_TTL (default 30-60 min)
- Rate limiting is implemented via reset-throttle.json (5/IP and 3/email for forgot-password)
- Email logic resides in auth-lib.php and auth/mail-lib.php
- Reset page path is configurable via CC_RESET_PAGE_PATH
- Tests can be run via php /alpha/sites/cc/auth/auth.test.php and mail.test.php

## Concepts
- password reset flow
- rate limiting
- SHA-256 token hashing
- PHP auth library
- environment variables

## Files
- `/alpha/sites/cc-admin/README.md`
- `/alpha/sites/cc-admin/reset-tokens.json`
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc/auth/mail-lib.php`
- `/alpha/sites/cc/auth/auth.test.php`

_Importance: 5 · Confidence: 1_
