---
type: FileRead
title: Read admin-ui.php
description: Examining shared administrative UI chrome
resource: agentmemory://observation/obs_mxoqesdm_54d33e8c6bde
tags: ["PHP shared UI components", "CSS variables", "security direct access prevention", "fileread"]
timestamp: 2026-12-15T13:22:55.402578+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 3
confidence: 1
---
# Summary

The user read the admin-ui.php file to understand how the administrative interface is styled and structured. This file provides a reusable HTML/CSS header for all admin pages.

## Facts
- File is located at /Volumes/alpha/sites/cc/admin/admin-ui.php
- It contains a function `cc_admin_head($title)` used to output standard HTML head and CSS for the admin panel.
- The file includes a security check to prevent direct access (exit if called directly).
- CSS defines a custom color palette using CSS variables: --ink, --muted, --paper, --accent, --line, --dark, and --card.

## Concepts
- PHP shared UI components
- CSS variables
- security direct access prevention

## Files
- `/Volumes/alpha/sites/cc/admin/admin-ui.php`

_Importance: 3 · Confidence: 1_
