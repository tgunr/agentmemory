---
type: CommandRun
title: curl checks show designs/ returns 404 despite file existing
description: Web server config likely blocks /designs/ path while root works
resource: agentmemory://observation/obs_mx8ytuxg_909fcb549207
tags: ["Apache/Nginx URL routing", "404 troubleshooting", "web server configuration", "commandrun"]
timestamp: 2026-12-04T12:34:16.660009+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 6
confidence: 1
---
# Summary

Despite the designs/index.php file existing on disk, both the directory and direct file URLs return 404, while the root index.php serves fine with a 200. This points to a web server configuration issue such as rewrite rules, vhost document root mismatch, or directory-level deny directives rather than a missing file.

## Facts
- File /var/www/html/cc/designs/index.php exists on disk (12704 bytes, owned by davec:davec)
- curl https://carltoncrafted.com/designs/ returns HTTP 404
- curl https://carltoncrafted.com/designs/index.php returns HTTP 404
- curl https://carltoncrafted.com/index.php returns HTTP 200
- Root index.php serves correctly, only /designs/ path is affected

## Concepts
- Apache/Nginx URL routing
- 404 troubleshooting
- web server configuration

## Files
- `/var/www/html/cc/designs/index.php`

_Importance: 6 · Confidence: 1_
