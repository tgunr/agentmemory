---
type: Error
title: SSH Python Patch Script Failure
description: Attempted remote patch of admin files via SSH failed due to syntax error
resource: agentmemory://observation/obs_mxoq40gb_abbbb9b38ea9
tags: ["SSH heredoc escaping", "Remote file patching", "Python string interpolation error", "error"]
timestamp: 2026-12-15T13:14:32.651822+00:00
source: agentmemory
session_id: local-f1828606f64443f46a17f93ee1f31900ace15d37cb15fbe12b84fa4849e5d3ca
importance: 5
confidence: 1
---
# Summary

The agent attempted to execute a complex remote patch using an SSH-wrapped Python script to update several PHP and JS files in the /alpha/sites/cc/admin/ directory. The operation failed because the shell incorrectly interpreted the HTML content within the Python heredoc, resulting in a syntax error.

## Facts
- The command attempted to run a multi-line Python script via SSH using a heredoc (EOF).
- The error "syntax error near unexpected token '<'" indicates a shell parsing failure, likely due to improper escaping of the triple-quoted Python strings containing HTML tags.
- The intended patches targeted admin-lib.php, admin-ui.php, and edit-bar.js to include reveal-in-finder.js.
- Exit code was 2.

## Concepts
- SSH heredoc escaping
- Remote file patching
- Python string interpolation error

## Files
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/admin/admin-ui.php`
- `/alpha/sites/cc/admin/edit-bar.js`

_Importance: 5 · Confidence: 1_
