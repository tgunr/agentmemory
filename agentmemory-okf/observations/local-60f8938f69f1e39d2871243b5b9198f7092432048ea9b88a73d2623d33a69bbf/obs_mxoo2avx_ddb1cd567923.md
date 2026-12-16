---
type: FileRead
title: Read admin library source code
description: Inspecting /alpha/sites/cc/admin/admin-lib.php via SSH
resource: agentmemory://observation/obs_mxoo2avx_ddb1cd567923
tags: ["PHP session hardening", "Webroot security", "Configuration management", "Admin bootstrapping", "fileread"]
timestamp: 2026-12-15T12:17:13.629711+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 6
confidence: 1
---
# Summary

The user executed an SSH command to extract specific lines from the administration library to understand the bootstrapping, configuration loading, and session management patterns used in the application.

## Facts
- The file contains the core administration logic for the "Carlton Crafted" site.
- Security configuration: credentials and audit data are stored outside the webroot (e.g., /alpha/sites/cc-admin/config.php).
- The script implements direct access prevention by checking if the script is the main file being executed.
- Session handling uses hardened cookie parameters (Secure, HttpOnly, SameSite=Lax).
- Configuration discovery follows a priority: CC_ADMIN_CONFIG env var > /alpha/sites/cc-admin/config.php > local fallback.

## Concepts
- PHP session hardening
- Webroot security
- Configuration management
- Admin bootstrapping

## Files
- `/alpha/sites/cc/admin/admin-lib.php`

_Importance: 6 · Confidence: 1_
