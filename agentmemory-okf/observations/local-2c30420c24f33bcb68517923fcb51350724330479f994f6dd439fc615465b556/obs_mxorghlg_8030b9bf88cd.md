---
type: file_write
title: Create mock password-reset API
description: Implementing a test-only mock for authentication workflows
resource: agentmemory://observation/obs_mxorghlg_8030b9bf88cd
tags: ["mock API", "password reset flow", "token-based authentication", "state persistence", "PHP", "file_write"]
timestamp: 2026-12-15T13:52:14.356635+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

A mock PHP authentication API was created to facilitate testing of password reset flows. It simulates token generation, expiration, and usage via a local JSON file to avoid needing a full database or mail server.

## Facts
- Implements POST /auth/forgot-password and POST /auth/reset-password
- Uses tokens.json for state persistence (tokens and simulated mail)
- Includes test helpers: /auth/test-last-mail and /auth/test-expire
- Simulates rate limiting if email contains 'ratelimit'
- Password reset requires minimum 12 characters

## Concepts
- mock API
- password reset flow
- token-based authentication
- state persistence
- PHP

## Files
- `/tmp/cc-reset-test.aT5xlW/auth/index.php`
- `/tmp/cc-reset-test.aT5xlW/auth/tokens.json`

_Importance: 5 · Confidence: 1_
