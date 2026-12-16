---
type: CommandRun
title: Inspect Apache config and admin library functions
description: Remote inspection of server configuration and PHP admin logic via SSH
resource: agentmemory://observation/obs_mxoruojs_f774c7ebfdc4
tags: ["Apache VirtualHost", "PHP Session Management", "Environment Variables", "Access Control List", "PHP admin library", "commandrun"]
timestamp: 2026-12-15T14:03:16.552699+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 6
confidence: 1
---
# Summary

The user executed a remote command to inspect the Apache SSL configuration and the core administrative library functions. This reveals the file system structure, security constraints for panel previews, and how the admin component handles configuration and data directories.

## Facts
- Apache VirtualHost for carltoncrafted.com uses DocumentRoot /alpha/sites/cc
- Panel design previews are aliased to /beta/design/PanelWebcache
- Source files in /beta/design/PanelWebcache/source are explicitly denied via Apache
- cc_admin_config_path() prioritizes CC_ADMIN_CONFIG env, then /alpha/sites/cc-admin/config.php, then local fallback
- cc_admin_data_dir() defaults to /alpha/sites/cc-admin or ../admin-data
- cc_admin_is_https() checks $_SERVER['HTTPS'] and X-FORWARDED-PROTO

## Concepts
- Apache VirtualHost
- PHP Session Management
- Environment Variables
- Access Control List
- PHP admin library

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/alpha/sites/cc/admin/admin-lib.php`

_Importance: 6 · Confidence: 1_
