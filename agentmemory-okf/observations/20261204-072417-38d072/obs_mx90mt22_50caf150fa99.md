---
type: CommandRun
title: Inspect Apache vhosts and site assets for carltoncrafted.com/carltoncreation.com
description: SSH to 10.1.2.1 to read Apache config, list site files, and check PHP/file types
resource: agentmemory://observation/obs_mx90mt22_50caf150fa99
tags: ["Apache virtual host configuration", "DocumentRoot", "SSH remote command execution", "WebP vs PNG file type detection", "PHP opening tag", "commandrun"]
timestamp: 2026-12-04T13:24:46.874753+00:00
source: agentmemory
session_id: 20261204_072417_38d072
importance: 3
confidence: 1
---
# Summary

An SSH command to 10.1.2.1 checked Apache virtual host mappings and enumerated site files under /alpha/sites/cc. The key finding is that both carltoncrafted.com and carltoncreation.com resolve to the same DocumentRoot, and one file named .png is actually WebP, which may affect image handling or caching.

## Facts
- All three vhosts share DocumentRoot /alpha/sites/cc: carltoncrafted.com-le-ssl.conf (ServerName carltoncrafted.com), carltoncreation-le-ssl.conf (ServerName carltoncreation.com), and carltoncreation.conf (ServerName carltoncreation.com, line 11 DocumentRoot /alpha/sites/cc).
- /alpha/sites/cc/index.php contains a PHP opening tag at line 559.
- /alpha/sites/cc/files/drag-and-drop-img-561.png is actually WebP/RIFF (VP8), 1588x1588, despite the .png extension.
- /alpha/sites/cc/files/drag-and-drop-img-586.png is a real PNG, 1588x748, 8-bit RGB, non-interlaced.
- Site asset tree includes /alpha/sites/cc/signs (signs.html, stacks.css/js, drag-and-drop-img-1574.png), /alpha/sites/cc/designs/index.php, and /alpha/sites/cc/pages (aboutus.html, contact.php, coming-soon.html with per-page _files asset folders).

## Concepts
- Apache virtual host configuration
- DocumentRoot
- SSH remote command execution
- WebP vs PNG file type detection
- PHP opening tag

## Files
- `/etc/apache2/sites-enabled/carltoncrafted.com-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncreation-le-ssl.conf`
- `/etc/apache2/sites-enabled/carltoncreation.conf`
- `/alpha/sites/cc/index.php`
- `/alpha/sites/cc/files/drag-and-drop-img-561.png`
- `/alpha/sites/cc/files/drag-and-drop-img-586.png`

_Importance: 3 · Confidence: 1_
