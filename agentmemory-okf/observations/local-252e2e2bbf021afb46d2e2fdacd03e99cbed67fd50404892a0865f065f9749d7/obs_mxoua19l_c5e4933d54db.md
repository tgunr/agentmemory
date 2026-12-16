---
type: file_edit
title: Fix password reset link extraction in E2E test
description: Updating regex match index in auth.e2e.test.php
resource: agentmemory://observation/obs_mxoua19l_c5e4933d54db
tags: ["regex match groups", "PHP preg_match", "E2E testing", "quoted-printable decoding", "file_edit"]
timestamp: 2026-12-15T15:11:12.105944+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

The regex match index was incorrectly returning only the captured token group ($m[1]). It has been updated to return the entire matched URL string ($m[0]) to satisfy the requirements of the link_from_mail function.

## Facts
- Changed preg_match return index from $m[1] to $m[0]
- The change ensures the full URL is returned instead of just the token group
- Target file is an end-to-end test script for authentication

## Concepts
- regex match groups
- PHP preg_match
- E2E testing
- quoted-printable decoding

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5/auth.e2e.test.php`

_Importance: 5 · Confidence: 1_
