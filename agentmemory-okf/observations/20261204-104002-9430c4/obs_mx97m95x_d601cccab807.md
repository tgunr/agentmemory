---
type: CommandRun
title: Inspect remote PHP designs gallery via SSH
description: ssh root@10.1.2.1 wc/stat/head on /alpha/sites/cc/designs/index.php
resource: agentmemory://observation/obs_mx97m95x_d601cccab807
tags: ["SSH remote file inspection", "PHP web gallery", "manifest.json", "Apache Alias", "natural sort", "URL encoding path segments", "commandrun"]
timestamp: 2026-12-04T16:40:18.405228+00:00
source: agentmemory
session_id: 20261204_104002_9430c4
importance: 4
confidence: 1
---
# Summary

An SSH command was executed to inspect a remote PHP file serving as a designs gallery for Carlton Creation. The file reads categories and designs from a live render cache manifest, does not copy design files into the webroot, and serves thumbnails via Apache Alias. It supports category filtering, natural sorting, URL-encoded paths for unicode filenames, and produces styled HTML output.

## Facts
- SSH to root@10.1.2.1 with BatchMode=yes and ConnectTimeout=8
- Command: wc -l, stat, head -80 on /alpha/sites/cc/designs/index.php
- File is 256 lines, 12381 bytes, regular file, mode 0644, owned by root:root
- Modified 2026-12-04 07:30:04 -0600; accessed 2026-12-04 07:25:34 -0600
- PHP reads manifest from /beta/design/PanelWebcache/manifest.json
- No design files copied into webroot; thumbnails served via Apache Alias -> /panels
- Categories from manifest JSON; filtered by ?cat= GET parameter
- Natural sort (strnatcasecmp) by display name within category
- urlenc() URL-encodes each path segment, keeps slashes, handles spaces/unicode
- HTML output uses Barlow font, custom CSS variables, card-based gallery layout

## Concepts
- SSH remote file inspection
- PHP web gallery
- manifest.json
- Apache Alias
- natural sort
- URL encoding path segments

## Files
- `/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
