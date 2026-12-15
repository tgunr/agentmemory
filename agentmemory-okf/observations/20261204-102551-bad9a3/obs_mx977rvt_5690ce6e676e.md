---
type: FileRead
title: Read index.php for Panel Designs gallery
description: /Volumes/alpha/sites/cc/designs/index.php
resource: agentmemory://observation/obs_mx977rvt_5690ce6e676e
tags: ["PHP manifest driven UI", "Apache Alias", "natural sort", "dynamic category filtering", "fileread"]
timestamp: 2026-12-04T16:29:02.825962+00:00
source: agentmemory
session_id: 20261204_102551_bad9a3
importance: 3
confidence: 1
---
# Summary

The user read the index.php file of the Panel Designs gallery. This file serves as the main entry point for browsing designs, loading them dynamically from a JSON manifest and using CSS variables for styling.

## Facts
- The page displays a gallery of panel designs.
- It reads design metadata from a manifest file located at /beta/design/PanelWebcache/manifest.json.
- Design files are not in the webroot; thumbnails are served via an Apache Alias to /panels.
- The script uses a $_GET['cat'] parameter to filter designs by category.
- Natural sorting is applied to designs within a category using strnatcasecmp.

## Concepts
- PHP manifest driven UI
- Apache Alias
- natural sort
- dynamic category filtering

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 3 · Confidence: 1_
