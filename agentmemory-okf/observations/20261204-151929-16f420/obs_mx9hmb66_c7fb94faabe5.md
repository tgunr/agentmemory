---
type: CommandRun
title: Inspect PanelWebcache and design index script
description: Remote investigation of Panel Designs gallery architecture
resource: agentmemory://observation/obs_mx9hmb66_c7fb94faabe5
tags: ["render cache", "Apache Alias", "JSON manifest", "PHP web application", "URL encoding", "commandrun"]
timestamp: 2026-12-04T21:20:17.166595+00:00
source: agentmemory
session_id: 20261204_151929_16f420
importance: 5
confidence: 1
---
# Summary

Executed a remote SSH command to inspect the contents and metadata of the PanelWebcache directory and examine the design gallery's PHP implementation. This reveals that design files are not in the webroot, but are instead served via an Apache alias from the cache directory.

## Facts
- The Panel Designs gallery reads from a live render cache located at /beta/design/PanelWebcache
- The cache contains a manifest.json (37224 bytes) and a .render-state.json
- The gallery uses an Apache Alias to serve thumbnails via /panels/
- The PHP script /alpha/sites/cc/designs/index.php parses the manifest.json to categorize designs
- Filenames in the manifest can contain spaces/unicode, requiring rawurlencode for URLs

## Concepts
- render cache
- Apache Alias
- JSON manifest
- PHP web application
- URL encoding

## Files
- `/beta/design/PanelWebcache/manifest.json`
- `/alpha/sites/cc/designs/index.php`

_Importance: 5 · Confidence: 1_
