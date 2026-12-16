---
type: CommandRun
title: Inspect web root configuration and index.php
description: Exploring the filesystem and initial file contents of the web server
resource: agentmemory://observation/obs_mxoqhtow_8f683b63decd
tags: ["RapidWeaver", "Stacks plugin", "web root configuration", "PHP configuration", "commandrun"]
timestamp: 2026-12-15T13:25:17.072534+00:00
source: agentmemory
session_id: local-02687f09c1becde0555d3822a4a28f450e576dfb282fb9822bbc3aa8b1a7b6d0
importance: 4
confidence: 1
---
# Summary

The agent inspected the web directory to understand the technology stack and configuration files. Initial findings indicate a RapidWeaver site utilizing Stacks plugins and specific directory structures for assets.

## Facts
- Site is built using RapidWeaver and the Stacks plugin (v5.1.1).
- Web root is located at /Volumes/www/html/cc.
- Primary CSS is loaded from rw_common/themes/FDY/consolidated.css.
- The site uses jQuery 2.2.4 and Bootstrap bundle.
- Commands executed to read index.php, .htaccess, .user.ini, and list contents of the 'files' directory.

## Concepts
- RapidWeaver
- Stacks plugin
- web root configuration
- PHP configuration

## Files
- `/Volumes/www/html/cc/index.php`
- `/Volumes/www/html/cc/.htaccess`
- `/Volumes/www/html/cc/.user.ini`
- `/Volumes/www/html/cc/files`

_Importance: 4 · Confidence: 1_
