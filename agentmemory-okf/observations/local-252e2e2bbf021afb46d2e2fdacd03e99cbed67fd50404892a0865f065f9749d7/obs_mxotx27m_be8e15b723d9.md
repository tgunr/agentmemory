---
type: CommandRun
title: Read .htaccess for Carlton Crafted auth site
description: Inspecting server configuration via SSH
resource: agentmemory://observation/obs_mxotx27m_be8e15b723d9
tags: ["Apache .htaccess", "URL rewriting", "Access control", "FilesMatch", "commandrun"]
timestamp: 2026-12-15T15:01:06.802558+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The user executed an SSH command to inspect the .htaccess file in the Carlton Crafted authentication directory. This reveals security restrictions on core library files and URL rewriting logic for password recovery flows.

## Facts
- File location: /alpha/sites/cc/auth/.htaccess
- Direct access to auth-lib.php, mail-lib.php, and .test.php is denied via FilesMatch
- RewriteRules provide clean URLs for forgot-password and reset-password

## Concepts
- Apache .htaccess
- URL rewriting
- Access control
- FilesMatch

## Files
- `/alpha/sites/cc/auth/.htaccess`

_Importance: 4 · Confidence: 1_
