---
type: file_edit
title: Update auth test case for per-email throttling
description: Refining assertions in auth.test.php
resource: agentmemory://observation/obs_mxorayze_17fed67c8210
tags: ["rate limiting", "per-email throttle", "IP throttling", "unit testing", "PHP testing", "file_edit"]
timestamp: 2026-12-15T13:47:56.954602+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

The developer updated the authentication test suite to more accurately reflect and validate the behavior of per-email rate limiting. The new assertions ensure that email-based caps persist across IP changes while remaining independent of other users on the same IP.

## Facts
- Modified test logic to clarify the distinction between IP-based and email-based throttling.
- The test now explicitly checks that a previously throttled email is refused even from a fresh IP (429 status).
- The test verifies that a different email from the same IP is allowed (200 status).

## Concepts
- rate limiting
- per-email throttle
- IP throttling
- unit testing
- PHP testing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_895d5f81/auth/auth.test.php`

_Importance: 5 · Confidence: 1_
