---
type: CommandRun
title: Search for admin UI components via SSH
description: Grep for admin edit bar and popup references in remote site
resource: agentmemory://observation/obs_mxoq3k30_c3e19b8e611f
tags: ["PHP admin UI", "remote command execution", "grep search", "commandrun"]
timestamp: 2026-12-15T13:14:11.436846+00:00
source: agentmemory
session_id: local-f1828606f64443f46a17f93ee1f31900ace15d37cb15fbe12b84fa4849e5d3ca
importance: 4
confidence: 1
---
# Summary

The user searched for specific administrative UI function calls across several PHP files on a remote server. This identifies the locations where admin edit bars and design selection scripts are implemented in the codebase.

## Facts
- Command executed on remote host 10.1.2.1 via SSH
- Found cc_admin_edit_bar call in designs/index.php at line 894
- Found cc_admin_design_selection_script call in admin/admin-ui.php at line 47
- Target directory: /alpha/sites/cc

## Concepts
- PHP admin UI
- remote command execution
- grep search

## Files
- `/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/admin/admin-ui.php`
- `/alpha/sites/cc/admin/marks.php`

_Importance: 4 · Confidence: 1_
