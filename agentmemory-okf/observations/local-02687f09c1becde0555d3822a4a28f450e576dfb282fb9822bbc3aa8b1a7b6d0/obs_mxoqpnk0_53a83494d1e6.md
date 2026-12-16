---
type: CommandRun
title: Inspect server directory and Apache configuration
description: Remote SSH command to audit site files and vhost settings
resource: agentmemory://observation/obs_mxoqpnk0_53a83494d1e6
tags: ["Apache vhost", "DocumentRoot", ".htaccess", "PHP configuration", "SSH remote command", "commandrun"]
timestamp: 2026-12-15T13:31:22.368728+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 5
confidence: 1
---
# Summary

Executed a remote SSH command to list files in the admin directories and inspect the .htaccess and Apache vhost configuration. This provides context on the web server environment and directory structure for carltoncrafted.com.

## Facts
- DocumentRoot is set to /alpha/sites/cc
- ServerName is carltoncrafted.com
- .htaccess contains PHP module configurations for max_execution_time, post_max_size, and upload limits
- Site files include admin-lib.php, admin-ui.php, and various JS assets
- Files are owned by www-data:www-data, except .htaccess which is owned by root:www-data

## Concepts
- Apache vhost
- DocumentRoot
- .htaccess
- PHP configuration
- SSH remote command

## Files
- `/alpha/sites/cc/admin/`
- `/alpha/sites/cc-admin/`
- `/alpha/sites/cc/.htaccess`
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`

_Importance: 5 · Confidence: 1_
