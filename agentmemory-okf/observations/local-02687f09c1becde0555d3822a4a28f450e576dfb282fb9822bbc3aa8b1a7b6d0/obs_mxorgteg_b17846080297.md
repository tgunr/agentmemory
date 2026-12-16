---
type: file_edit
title: Document Password Reset API Specification
description: Detailed technical documentation for the /auth/ endpoints
resource: agentmemory://observation/obs_mxorgteg_b17846080297
tags: ["password reset flow", "CSPRNG tokens", "rate limiting", "anti-enumeration", "session revocation", "SHA-256 hashing", "file_edit"]
timestamp: 2026-12-15T13:52:29.656615+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

The documentation for the password reset API was updated to include specific endpoint behaviors, security implementations (token hashing, rate limiting, anti-enumeration), and configuration details. This provides a complete technical reference for the authentication flow and its testing procedures.

## Facts
- Endpoints: POST /auth/forgot-password and POST /auth/reset-password
- Token mechanism: 32 CSPRNG bytes, SHA-256 hashed before storage in /alpha/sites/cc-admin/reset-tokens.json
- Security: Single-use tokens, session revocation on success, and fixed 300ms delay to prevent email enumeration
- Rate limiting: 5/IP and 3/email for forgot-password via reset-throttle.json; 10/IP for reset-password
- Password policy: 12+ characters, must differ from current password
- Audit logging: Handled via audit.log with truncated hashes for email addresses

## Concepts
- password reset flow
- CSPRNG tokens
- rate limiting
- anti-enumeration
- session revocation
- SHA-256 hashing

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc-admin/reset-tokens.json`
- `/alpha/sites/cc/auth/auth.test.php`

_Importance: 5 · Confidence: 1_
