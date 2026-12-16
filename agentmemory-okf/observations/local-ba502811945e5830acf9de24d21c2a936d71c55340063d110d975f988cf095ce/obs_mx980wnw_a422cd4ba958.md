---
type: FileRead
title: Read Panel Designs index.php
description: /Volumes/alpha/sites/cc/designs/index.php
resource: agentmemory://observation/obs_mx980wnw_a422cd4ba958
tags: ["PHP manifest driven UI", "Apache Alias", "JSON manifest", "natural sort", "fileread"]
timestamp: 2026-12-04T16:51:42.044090+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 3
confidence: 1
---
# Summary

The user read the index.php file for the Panel Designs gallery. This file acts as a dynamic controller that parses a JSON manifest to display categorized design thumbnails, utilizing an Apache Alias for file serving.

## Facts
- The script reads a manifest file from /beta/design/PanelWebcache/manifest.json
- Design files are not in the webroot; thumbnails are served via Apache Alias to /panels
- The page categorizes designs based on the 'cat' GET parameter
- Uses natural sorting (strnatcasecmp) for design names within categories
- Includes utility functions: esc() for HTML escaping, urlenc() for path encoding, and dispName() for formatting names

## Concepts
- PHP manifest driven UI
- Apache Alias
- JSON manifest
- natural sort

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 3 · Confidence: 1_
