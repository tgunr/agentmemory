---
type: file_edit
title: Fix regex capturing group in auth e2e test
description: Updating link_from_mail to correctly extract token
resource: agentmemory://observation/obs_mxou3luz_8785e7cbace0
tags: ["regex capturing groups", "PHP preg_match", "e2e testing", "file_edit"]
timestamp: 2026-12-15T15:06:12.203656+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 5
confidence: 1
---
# Summary

The regex used to extract reset-password tokens from email bodies was corrected by adding a capturing group. This ensures the `link_from_mail` function returns the actual token string instead of null or an incomplete match.

## Facts
- The original regex matched the token but did not use a capturing group to retrieve it.
- Added parentheses around the token pattern `([A-Za-z0-9_\-]+)` to allow `$m[1]` to return the token value.
- The change is located in the `link_from_mail` function within a test file.

## Concepts
- regex capturing groups
- PHP preg_match
- e2e testing

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_ceef76c5/auth.e2e.test.php`

_Importance: 5 · Confidence: 1_
