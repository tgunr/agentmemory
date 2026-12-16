---
type: conversation
title: API Contract for Auth Reset Flow
description: Handover of requirements from sibling UI task
resource: agentmemory://observation/obs_mxor2pme_20d3a13ddc3a
tags: ["API Contract", "Authentication Flow", "Password Reset", "RESTful API", "conversation"]
timestamp: 2026-12-15T13:41:31.574173+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 7
confidence: 1
---
# Summary

A sibling UI task provided the API contract for the password reset functionality. The implementation must handle specific endpoints under /auth/ to satisfy the UI's expectations for forgot-password and reset-password flows.

## Facts
- POST /auth/forgot-password expects {"email": string} and returns 200 for success (regardless of account existence).
- POST /auth/reset-password expects {"token": string, "newPassword": string} and returns 200 or 400 with a message.
- Optional GET /auth/reset-password?token=... should return {"valid": true|false} to check token status.
- UI files are: admin/login.php, admin/forgot-password.php, and reset-password/index.php.

## Concepts
- API Contract
- Authentication Flow
- Password Reset
- RESTful API

## Files
- `admin/login.php`
- `admin/forgot-password.php`
- `reset-password/index.php`

_Importance: 7 · Confidence: 1_
