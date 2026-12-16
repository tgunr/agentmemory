---
type: FileRead
title: Read admin-ui.php
description: Examining shared admin UI chrome and styles
resource: agentmemory://observation/obs_mxoqns0d_f82b00ba1db1
tags: ["PHP shared UI components", "CSS custom properties", "Admin UI chrome", "fileread"]
timestamp: 2026-12-15T13:29:54.829253+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 3
confidence: 1
---
# Summary

The agent read `admin-ui.php` to understand the shared layout and styling used across the administrative interface. This file provides the common HTML structure and CSS variables for all admin pages.

## Facts
- The file is a helper script meant to be included, not accessed directly (includes a 403 check).
- Contains the `cc_admin_head($title)` function which outputs HTML head, meta tags, and CSS.
- Uses CSS custom properties (variables) for a consistent admin theme: --ink, --muted, --paper, --accent, --line, --dark, --card.
- Includes styles for UI components like .card, .notice, .error, .ok, .button, and .table.

## Concepts
- PHP shared UI components
- CSS custom properties
- Admin UI chrome

## Files
- `/Volumes/alpha/sites/cc/admin/admin-ui.php`

_Importance: 3 · Confidence: 1_
