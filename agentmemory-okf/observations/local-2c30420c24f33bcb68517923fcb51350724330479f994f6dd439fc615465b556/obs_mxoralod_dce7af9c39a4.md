---
type: file_write
title: Create shared password reset helpers
description: Implementing helper functions for admin password-reset UI
resource: agentmemory://observation/obs_mxoralod_dce7af9c39a4
tags: ["PHP API client", "cURL fallback", "authentication workflow", "password policy enforcement", "file_write"]
timestamp: 2026-12-15T13:47:39.709422+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The user created a shared PHP utility file containing helper functions for managing password resets. This utility handles API communication with the authentication backend and enforces password length requirements.

## Facts
- Defines CC_RESET_MIN_PASSWORD constant set to 12.
- Includes cc_reset_api_base() to determine the API endpoint based on environment or host.
- Implements cc_reset_api_request() using cURL or stream fallback for API communication.
- Designed to be included in /admin/forgot-password.php and /reset-password/.
- Security measure: Prevents direct web access to the helper file via SCRIPT_FILENAME check.

## Concepts
- PHP API client
- cURL fallback
- authentication workflow
- password policy enforcement

## Files
- `path/to/file (not explicitly named in tool_input but inferred as a shared helper)`

_Importance: 5 · Confidence: 1_
