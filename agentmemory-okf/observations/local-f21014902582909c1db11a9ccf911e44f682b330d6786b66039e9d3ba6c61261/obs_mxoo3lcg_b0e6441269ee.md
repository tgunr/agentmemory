---
type: FileRead
title: Read admin-ui.php
description: Examining shared admin UI chrome and styling
resource: agentmemory://observation/obs_mxoo3lcg_b0e6441269ee
tags: ["PHP shared UI components", "CSS custom properties", "Access control middleware", "HTML boilerplate", "fileread"]
timestamp: 2026-12-15T12:18:13.840278+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 3
confidence: 1
---
# Summary

The agent read `work/admin-ui.php` to understand how the admin interface is structured and styled. This file acts as a template/chrome provider for other admin pages in the system.

## Facts
- File contains a helper function `cc_admin_head($title)` for generating HTML head/styles.
- Uses CSS variables for a custom theme (colors: --ink, --muted, --paper, --accent, --line, --dark, --card).
- The file implements a security check to prevent direct access: returns 403 if accessed as a standalone script.
- Includes embedded CSS for layout components: .wrap, .header, .card, .notice, .error, .ok, and .button.

## Concepts
- PHP shared UI components
- CSS custom properties
- Access control middleware
- HTML boilerplate

## Files
- `work/admin-ui.php`

_Importance: 3 · Confidence: 1_
