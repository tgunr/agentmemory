---
type: FileRead
title: Read edit-bar.js implementation
description: Reviewing Carlton Crafted admin-mode design selection logic
resource: agentmemory://observation/obs_mxoo46vo_0f10f09139b5
tags: ["state management", "Pub/Sub pattern", "DOM manipulation", "Admin mode", "Carlton Crafted", "fileread"]
timestamp: 2026-12-15T12:18:41.748796+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 5
confidence: 1
---
# Summary

The file contains the implementation of the admin design selection tool. It handles the state management, DOM injection of checkboxes, and event dispatching for administrative design management.

## Facts
- The script manages a shared admin-mode selection for items in the 'designs' folder.
- Provides a Public API via window.CcAdminDesignSelection including .getSelected(), .select(), .deselect(), and .setAdminMode().
- Selection is tracked using a Map to preserve insertion order.
- Uses CustomEvent 'cc-design-selection-change' for change notifications.
- Integrates with server-rendered markup using data-cc-design-* attributes.
- Only loads in admin contexts (PHP pages via cc_admin_edit_bar or /admin/ status check).

## Concepts
- state management
- Pub/Sub pattern
- DOM manipulation
- Admin mode
- Carlton Crafted

## Files
- `edit-bar.js`

_Importance: 5 · Confidence: 1_
