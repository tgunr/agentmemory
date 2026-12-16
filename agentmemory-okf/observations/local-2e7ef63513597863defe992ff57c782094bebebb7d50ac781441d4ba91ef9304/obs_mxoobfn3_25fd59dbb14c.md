---
type: file_write
title: Create idempotency script for admin actions popup
description: Generating apply_actions_popup.py to automate admin UI integration
resource: agentmemory://observation/obs_mxoobfn3_25fd59dbb14c
tags: ["idempotent deployment", "PHP monkey patching", "admin UI integration", "automation script", "file_write"]
timestamp: 2026-12-15T12:24:19.695502+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 7
confidence: 1
---
# Summary

The agent created a Python deployment script to idempotently install an admin actions popup across the site structure. This ensures that both PHP-driven and static pages correctly load the admin selection UI without manual per-file editing.

## Facts
- Script copies actions-popup.js to /admin/actions-popup.js
- Appends cc_admin_actions_popup() to /admin/admin-lib.php
- Patches PHP pages to insert popup call after cc_admin_edit_bar()
- Patches /admin/edit-bar.js to dynamically load the popup script
- Implementation is idempotent and includes a --dry-run mode

## Concepts
- idempotent deployment
- PHP monkey patching
- admin UI integration
- automation script

## Files
- `apply_actions_popup.py`

_Importance: 7 · Confidence: 1_
