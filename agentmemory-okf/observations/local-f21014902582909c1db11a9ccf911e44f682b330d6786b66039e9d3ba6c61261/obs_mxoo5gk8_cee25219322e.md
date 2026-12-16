---
type: file_edit
title: Inject admin design selection script into admin-lib.php
description: Updating admin-lib.php to include shared selection store script
resource: agentmemory://observation/obs_mxoo5gk8_cee25219322e
tags: ["PHP script injection", "Admin authentication logic", "Shared state management", "file_edit"]
timestamp: 2026-12-15T12:19:40.952506+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 5
confidence: 1
---
# Summary

The patch inserts a call to cc_admin_design_selection_script() into the admin library. This ensures that the shared admin selection store for designs-folder checkboxes is loaded only when an admin is signed in.

## Facts
- Added a call to cc_admin_design_selection_script() inside the admin section.
- The script is specifically intended for signed-in admins to handle designs-folder checkboxes.
- The change is located at the end of a function block in work/admin-lib.php.

## Concepts
- PHP script injection
- Admin authentication logic
- Shared state management

## Files
- `work/admin-lib.php`

_Importance: 5 · Confidence: 1_
