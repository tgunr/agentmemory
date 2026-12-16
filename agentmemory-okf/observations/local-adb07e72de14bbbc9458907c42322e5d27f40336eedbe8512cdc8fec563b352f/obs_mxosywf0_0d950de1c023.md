---
type: FileRead
title: Read admin-ui.php via SSH
description: Examining shared header component for Carlton Crafted Admin
resource: agentmemory://observation/obs_mxosywf0_0d950de1c023
tags: ["PHP shared components", "CSS variables", "Admin UI", "Carlton Crafted", "fileread"]
timestamp: 2026-12-15T14:34:32.988873+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 3
confidence: 1
---
# Summary

The agent used SSH to read the first 60 lines of the admin UI component. This file provides the HTML head, CSS, and basic structure for the Carlton Crafted administration interface.

## Facts
- File location: /alpha/sites/cc/admin/admin-ui.php on remote host 10.1.2.1
- The file contains a function `cc_admin_head($title)` used as a shared component for /admin/* pages.
- The file includes embedded CSS variables for a specific theme (ink, muted, paper, accent, line, dark, card).
- Direct access to the file via URL returns a 403 Forbidden.

## Concepts
- PHP shared components
- CSS variables
- Admin UI
- Carlton Crafted

## Files
- `/alpha/sites/cc/admin/admin-ui.php`

_Importance: 3 · Confidence: 1_
