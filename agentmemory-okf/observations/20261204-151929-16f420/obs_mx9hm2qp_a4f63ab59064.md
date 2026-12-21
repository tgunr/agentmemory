---
type: CommandRun
title: Remote scan of designs index.php for manifest and preview references
description: SSH to root@10.1.2.1 and scan /alpha/sites/cc/designs/index.php for manifest, thumbnail, and preview code
resource: agentmemory://observation/obs_mx9hm2qp_a4f63ab59064
tags: ["PHP", "JSON manifest", "Apache Alias", "CSS aspect-ratio", "preview modes", "SSH remote command", "commandrun"]
timestamp: 2026-12-04T21:20:06.241129+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 4
confidence: 1
---
# Summary

An SSH-based inspection scanned the remote designs index page for manifest, thumbnail, and preview-related code. It revealed a JSON-driven category manifest, Apache-served thumbnails, and three preview styles. This helps understand the existing rendering and layout before making changes.

## Facts
- Command ran with BatchMode SSH as root@10.1.2.1 using a Python one-liner that filters lines by keywords manifest, json, tag, thumb, source, review, flag, categor, fetch(, api/.
- The script sets $MANIFEST to '/beta/design/PanelWebcache/manifest.json' and, when readable, json_decodes it and assigns the 'categories' array to $categories.
- Categories are looped and rendered into a category grid; each category entry uses 'thumb' and 'name', with helpers esc(), dispName(), and urlenc() for output.
- Preview modes are radio inputs named grid-style with data-preview-mode values original (black on white), gold (gold on black), and solid (solid inlay).
- Thumbnails are served via an Apache Alias mapping to /panels; CSS uses aspect-ratio for thumbnails, category cards, and lightbox stages.
- Empty state message: No designs found. Please run the renderer to generate previews.

## Concepts
- PHP
- JSON manifest
- Apache Alias
- CSS aspect-ratio
- preview modes
- SSH remote command

## Files
- `/alpha/sites/cc/designs/index.php`

_Importance: 4 · Confidence: 1_
