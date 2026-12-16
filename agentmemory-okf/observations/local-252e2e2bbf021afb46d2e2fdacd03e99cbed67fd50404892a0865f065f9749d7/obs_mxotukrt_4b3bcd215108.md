---
type: FileRead
title: Read admin password reset library
description: Examining /admin/reset-password-lib.php
resource: agentmemory://observation/obs_mxotukrt_4b3bcd215108
tags: ["PHP API client", "cURL fallback", "password security constraints", "environment-based configuration", "fileread"]
timestamp: 2026-12-15T14:59:10.889422+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The user read the shared library used by the password reset administration tools. This file provides critical utility functions for interacting with the password-reset API and enforcing security constraints like minimum password length.

## Facts
- File contains shared helpers for admin password-reset UI.
- Enforces a minimum password length of 12 characters via CC_RESET_MIN_PASSWORD.
- Uses cc_reset_api_base() to determine the API endpoint, defaulting to carltoncrafted.com.
- Implements cc_reset_api_request() using cURL or stream_context_create fallback for JSON API communication.
- Designed to prevent direct web access via SCRIPT_FILENAME check.

## Concepts
- PHP API client
- cURL fallback
- password security constraints
- environment-based configuration

## Files
- `/Volumes/alpha/sites/cc/admin/reset-password-lib.php`

_Importance: 4 · Confidence: 1_
