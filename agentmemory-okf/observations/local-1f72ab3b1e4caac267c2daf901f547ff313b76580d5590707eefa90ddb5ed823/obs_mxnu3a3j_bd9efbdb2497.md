---
type: FileRead
title: Read index.php for Panel Designs gallery
description: Exploring the design gallery implementation and data sourcing
resource: agentmemory://observation/obs_mxnu3a3j_bd9efbdb2497
tags: ["JSON manifest", "Apache Alias", "natural sort", "PHP template", "fileread"]
timestamp: 2026-12-14T22:18:10.783981+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 3
confidence: 1
---
# Summary

Read the main index.php file for the Panel Designs gallery. The file reveals that the gallery is data-driven, relying on a JSON manifest file located outside the webroot, and uses specific helper functions for URL encoding and HTML escaping.

## Facts
- The page renders designs from a live cache manifest located at /beta/design/PanelWebcache/manifest.json
- Design files are not in the webroot; thumbnails are served via an Apache Alias to /panels
- Categories and design data are parsed from a JSON manifest
- Designs are naturally sorted by display name within their category
- Uses a dark color scheme with gold accents (--accent: #d4af37)

## Concepts
- JSON manifest
- Apache Alias
- natural sort
- PHP template

## Files
- `/Volumes/alpha/sites/cc/designs/index.php`

_Importance: 3 · Confidence: 1_
