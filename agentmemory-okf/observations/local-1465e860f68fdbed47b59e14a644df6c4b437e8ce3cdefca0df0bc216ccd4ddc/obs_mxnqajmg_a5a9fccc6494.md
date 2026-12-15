---
type: FileRead
title: Read index.php for Panel Designs gallery
description: /Volumes/alpha/sites/cc/designs/index.php
resource: agentmemory://observation/obs_mxnqajmg_a5a9fccc6494
tags: ["PHP manifest driven UI", "Apache Alias", "JSON data loading", "natural sort", "URL encoding path segments", "fileread"]
timestamp: 2026-12-14T20:31:51.256601+00:00
source: agentmemory
session_id: local-1465e860f68fdbed47b59e14a644df6c4b437e8ce3cdefca0df0bc216ccd4ddc
importance: 3
confidence: 1
---
# Summary

The user inspected the main index file for the Panel Designs gallery. This reveals that the gallery is data-driven via a JSON manifest and relies on an external cache directory for assets rather than local webroot files.

## Facts
- The file serves as a gallery for Carlton Creation Panel Designs.
- It reads data from a manifest file located at /beta/design/PanelWebcache/manifest.json.
- Design files are not in the webroot; thumbnails are served via Apache Alias to /panels.
- The script handles category filtering via the 'cat' GET parameter.
- It uses natural sorting (strnatcasecmp) for design names within a category.

## Concepts
- PHP manifest driven UI
- Apache Alias
- JSON data loading
- natural sort
- URL encoding path segments

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 3 · Confidence: 1_
