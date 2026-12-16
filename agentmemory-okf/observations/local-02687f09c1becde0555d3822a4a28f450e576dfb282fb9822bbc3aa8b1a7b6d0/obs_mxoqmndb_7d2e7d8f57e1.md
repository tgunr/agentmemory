---
type: FileRead
title: Read admin-lib.php
description: Inspecting the core administration library for Carlton Crafted
resource: agentmemory://observation/obs_mxoqmndb_7d2e7d8f57e1
tags: ["PHP session security", "Configuration management", "Directory traversal prevention", "Webroot security", "environment variables", "fileread"]
timestamp: 2026-12-15T13:29:02.159572+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

The user read the core administrative library to understand the configuration loading sequence, session security protocols, and file path conventions. This provides context on how the system handles sensitive data and identifies the expected directory structure.

## Facts
- The file contains shared admin functions used by /admin/* and public PHP pages.
- Security architecture relies on keeping credentials and audit data outside the webroot (e.g., /alpha/sites/cc-admin/config.php).
- Includes a direct access guard using realpath comparison to prevent web-served access to the library file.
- Session management is hardened with secure, httponly, and SameSite=Lax cookie parameters.
- Configuration lookup order: CC_ADMIN_CONFIG env var > /alpha/sites/cc-admin/config.php > config.local.php.

## Concepts
- PHP session security
- Configuration management
- Directory traversal prevention
- Webroot security
- environment variables

## Files
- `/Volumes/alpha/sites/cc/admin/admin-lib.php`

_Importance: 5 · Confidence: 1_
