---
type: FileRead
title: Read index.php from Carlton Creation Designs
description: Remote file read via SSH
resource: agentmemory://observation/obs_mx974c8i_5aaebed77450
tags: ["PHP dynamic gallery", "JSON manifest pattern", "Apache Alias", "URL encoding for unicode paths", "Carlton Creation", "fileread"]
timestamp: 2026-12-04T16:26:22.578257+00:00
source: agentmemory
session_id: 20261204_102551_bfbf43
importance: 4
confidence: 1
---
# Summary

The agent retrieved the source code for the Panel Designs gallery page via SSH. The code reveals a dynamic gallery system that reads from a JSON manifest and handles category filtering via GET parameters.

## Facts
- File location: /alpha/sites/cc/designs/index.php
- The application uses a manifest file at /beta/design/PanelWebcache/manifest.json to drive the gallery.
- Design files are not stored in the webroot; thumbnails are served via an Apache Alias to /panels.
- The UI uses a "Barlow" font and a specific color palette (accent: #8a4b1c).

## Concepts
- PHP dynamic gallery
- JSON manifest pattern
- Apache Alias
- URL encoding for unicode paths
- Carlton Creation

## Files
- `/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
