---
type: CommandRun
title: Inspect Admin UI Shell and Marks logic
description: Remote SSH command to examine admin-ui.php and marks.php
resource: agentmemory://observation/obs_mxoq3mhp_d0fa87e46f82
tags: ["PHP shared templates", "CSS custom properties", "remote command execution", "admin interface architecture", "commandrun"]
timestamp: 2026-12-15T13:14:14.557460+00:00
source: agentmemory
session_id: local-f1828606f64443f46a17f93ee1f31900ace15d37cb15fbe12b84fa4849e5d3ca
importance: 4
confidence: 1
---
# Summary

The agent used SSH to remotely inspect the PHP files responsible for the admin interface. This was done to understand the layout structure and how administrative controls (like the edit bar) are integrated into the marking system.

## Facts
- Examined the first 80 lines of admin/admin-ui.php via SSH.
- Searched for "cc_admin_edit_bar" or "admin-ui" in admin/marks.php.
- admin/admin-ui.php provides a shared CSS/HTML header function `cc_admin_head` for the Carlton Crafted Admin.
- The admin UI uses a custom CSS variable-based design system (e.g., --ink, --accent, --paper).

## Concepts
- PHP shared templates
- CSS custom properties
- remote command execution
- admin interface architecture

## Files
- `/alpha/sites/cc/admin/admin-ui.php`
- `/alpha/sites/cc/admin/marks.php`

_Importance: 4 · Confidence: 1_
