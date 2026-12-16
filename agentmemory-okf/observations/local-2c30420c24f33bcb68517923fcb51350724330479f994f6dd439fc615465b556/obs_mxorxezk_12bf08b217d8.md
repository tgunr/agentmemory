---
type: CommandRun
title: Run E2E password-reset UI tests
description: Executing bash-based end-to-end integration tests
resource: agentmemory://observation/obs_mxorxezk_12bf08b217d8
tags: ["end-to-end testing", "E2E", "CSRF protection", "PHP web application", "integration testing", "commandrun"]
timestamp: 2026-12-15T14:05:24.128391+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The user executed a bash script containing end-to-end tests for the password reset workflow. The script verifies UI elements, accessibility roles (role="status"), CSRF token presence, and error handling for invalid emails or rate limiting.

## Facts
- Tests target a PHP-based UI running on 127.0.0.1:8099
- Tests use a mock API on port 8098
- Test suite covers login banners, forgot-password forms, CSRF protection, validation errors, and token-based reset pages
- Uses curl with cookie jars to maintain session state

## Concepts
- end-to-end testing
- E2E
- CSRF protection
- PHP web application
- integration testing

## Files
- `auth/tokens.json`

_Importance: 5 · Confidence: 1_
