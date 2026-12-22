---
type: CommandRun
title: SSH check of PHP path and syntax
description: Remote diagnostic on 10.1.2.1 for /www/html/cc and /alpha/sites/cc
resource: agentmemory://observation/obs_mxf06lfz_1f17a71b5b68
tags: ["SSH", "PHP syntax linting", "path resolution", "symlink canonicalization", "web server directory layout", "commandrun"]
timestamp: 2026-12-08T17:58:47.567218+00:00
source: agentmemory
session_id: local-87b19e787e0df075e2431149ef544ec9417eb902a6b4fdf37fd691383558340f
importance: 2
confidence: 1
---
# Summary

A remote SSH diagnostic resolved /www/html/cc to /var/www/html/cc and confirmed both site directories exist under www-data ownership. PHP syntax validation of the designs index file passed with no errors, indicating the checked file is syntactically valid.

## Facts
- SSH command ran successfully via terminal tool with exit_code 0 and no error.
- Command used root@10.1.2.1 with SSH ConnectTimeout=8 and tool timeout=60.
- readlink -f /www/html/cc returned /var/www/html/cc.
- ls -ld showed /alpha/sites/cc as drwxrwxr-x owned by www-data:www-data, dated Dec 4 07:26.
- ls -ld showed /www/html/cc as drwxrwxr-x owned by www-data:www-data, dated Dec 4 06:47.
- php -l /alpha/sites/cc/designs/index.php reported no syntax errors.

## Concepts
- SSH
- PHP syntax linting
- path resolution
- symlink canonicalization
- web server directory layout

## Files
- `/www/html/cc`
- `/var/www/html/cc`
- `/alpha/sites/cc`
- `/alpha/sites/cc/designs/index.php`

_Importance: 2 · Confidence: 1_
