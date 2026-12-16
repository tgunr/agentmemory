---
type: FileRead
title: Read live/designs-index.php
description: Examining the Panel Designs gallery implementation
resource: agentmemory://observation/obs_mxoo2ggf_a5b03fc7719e
tags: ["PHP manifest-driven UI", "Apache Alias", "natural sort (strnatcasecmp)", "JSON data integration", "fileread"]
timestamp: 2026-12-15T12:17:20.847164+00:00
source: agentmemory
session_id: local-2e7ef63513597863defe992ff57c782094bebebb7d50ac781441d4ba91ef9304
importance: 3
confidence: 1
---
# Summary

The user read the source code for the designs index page. This file manages the display of design categories and individual designs using a JSON manifest and an optional complexity estimation file.

## Facts
- The file reads a manifest from '/beta/design/PanelWebcache/manifest.json'
- Design files are not in the webroot; thumbnails are served via Apache Alias to /panels
- Uses an optional 'estimate-data.json' for design complexity/cost estimation
- Includes 'admin/admin-lib.php' if present for bootstrap
- Implements natural sorting for design names within categories

## Concepts
- PHP manifest-driven UI
- Apache Alias
- natural sort (strnatcasecmp)
- JSON data integration

## Files
- `live/designs-index.php`

_Importance: 3 · Confidence: 1_
