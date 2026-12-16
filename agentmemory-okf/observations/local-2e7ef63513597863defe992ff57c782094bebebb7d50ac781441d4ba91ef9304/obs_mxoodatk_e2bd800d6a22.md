---
type: CommandRun
title: Analyze admin design and actions popup logic
description: Searching for design root and admin popup implementation via SSH
resource: agentmemory://observation/obs_mxoodatk_e2bd800d6a22
tags: ["PHP backend logic", "Admin UI components", "JavaScript injection", "Single source of truth", "cc_designs_root", "commandrun"]
timestamp: 2026-12-15T12:25:46.760869+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 5
confidence: 1
---
# Summary

The user ran a complex grep command via SSH to map out the relationship between design library paths, the design root function, and the admin actions popup mechanism. This reveals how administrative UI components (like the actions popup) are injected into selection-based pages.

## Facts
- cc_designs_root() is the canonical home for design library paths.
- cc_admin_actions_popup() emits /admin/actions-popup.js for signed-in admins.
- cc_admin_actions_popup() mirrors cc_admin_edit_bar() logic.
- The actions popup script is gated by cc_admin_hint cookie or selection state.

## Concepts
- PHP backend logic
- Admin UI components
- JavaScript injection
- Single source of truth
- cc_designs_root

## Files
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/admin/edit-bar.js`

_Importance: 5 · Confidence: 1_
