---
type: CommandRun
title: Inspect Carlton site storage and draft directories
description: Located /Volumes/alpha/sites/cc with PHP site files and /Volumes/www/html/ctc draft
resource: agentmemory://observation/obs_mvdt0x6k_669fc774d62f
tags: ["site storage layout", "PHP site deployment", "volume mount inspection", "draft staging directory", "commandrun"]
timestamp: 2026-10-18T12:31:14.678157+00:00
source: agentmemory
session_id: 20261018_072104_8693cd
importance: 4
confidence: 1
---
# Summary

The agent probed mounted volumes to find the live Carlton (cc) site storage and its mapping/defaults, and checked whether a draft existed at /Volumes/www/html/ctc/. The cc site is a PHP application with oauth and rw_common directories, while the ctc path hosts only a single static index.html draft.

## Facts
- /Volumes/alpha/sites/ contains PMN, andescotia, cc, linzbilt, polymicrosystems, polymicrosystems.com, www.polymicrosystems.com
- /Volumes/alpha/sites/cc is a PHP site: index.php (25808 bytes), .htaccess, .user.ini, sitemap.xml, test.php, test_php.php
- /Volumes/alpha/sites/cc subdirectories: files, oauth, pages, resources, rw_common, signs, wall
- /Volumes/alpha/sites/cc modified Jun 23 10:40; oauth modified Jun 23 10:52
- /Volumes/www/html/ctc/ contains only index.html (17185 bytes), dated Oct 18 07:29
- Volumes owned by user davec, directories mode drwx------ (700)

## Concepts
- site storage layout
- PHP site deployment
- volume mount inspection
- draft staging directory

## Files
- `/Volumes/alpha/sites/cc`
- `/Volumes/alpha/sites/cc/index.php`
- `/Volumes/alpha/sites/cc/.htaccess`
- `/Volumes/alpha/sites/cc/.user.ini`
- `/Volumes/alpha/sites/cc/oauth`
- `/Volumes/alpha/sites/cc/rw_common`
- `/Volumes/www/html/ctc/index.html`

_Importance: 4 · Confidence: 1_
