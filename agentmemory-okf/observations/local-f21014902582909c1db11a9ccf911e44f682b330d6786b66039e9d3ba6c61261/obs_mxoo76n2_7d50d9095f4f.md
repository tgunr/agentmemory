---
type: CommandRun
title: Deploy code changes to remote server via SSH
description: Copying files from staging to production directory on 10.1.2.1
resource: agentmemory://observation/obs_mxoo76n2_7d50d9095f4f
tags: ["remote deployment", "SSH file transfer", "PHP linting", "checksum verification", "file permissions", "commandrun"]
timestamp: 2026-12-15T12:21:01.406313+00:00
source: agentmemory
session_id: local-f21014902582909c1db11a9ccf911e44f682b330d6786b66039e9d3ba6c61261
importance: 6
confidence: 1
---
# Summary

The deployment command successfully transferred several PHP and JS files to the remote server, applied correct file permissions and ownership, and verified the deployment via syntax linting and checksum validation.

## Facts
- Copied admin-lib.php, admin-ui.php, marks.php, edit-bar.js, design-selection.js, and designs/index.php from /tmp/ccstage/ to /alpha/sites/cc/
- Set ownership to www-data:www-data for /alpha/sites/cc/admin/ files
- Set ownership to davec:davec and mode 664 for /alpha/sites/cc/designs/index.php
- Performed syntax checks using php -l on admin-lib.php and designs/index.php
- Verified integrity of design-selection.js using sha256sum

## Concepts
- remote deployment
- SSH file transfer
- PHP linting
- checksum verification
- file permissions

## Files
- `/alpha/sites/cc/admin/admin-lib.php`
- `/alpha/sites/cc/admin/admin-ui.php`
- `/alpha/sites/cc/admin/marks.php`
- `/alpha/sites/cc/admin/edit-bar.js`
- `/alpha/sites/cc/admin/design-selection.js`
- `/alpha/sites/cc/designs/index.php`

_Importance: 6 · Confidence: 1_
