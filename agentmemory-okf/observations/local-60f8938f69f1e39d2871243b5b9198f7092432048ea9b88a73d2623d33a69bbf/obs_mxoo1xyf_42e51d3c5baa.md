---
type: CommandRun
title: Remote investigation of design gallery logic
description: SSH command to inspect index.php, manifest, and admin-lib.php
resource: agentmemory://observation/obs_mxoo1xyf_42e51d3c5baa
tags: ["PHP render cache", "Apache Alias", "JSON manifest", "natural sort", "decoupled assets", "commandrun"]
timestamp: 2026-12-15T12:16:56.871949+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

An attempt was made to audit the design gallery implementation by inspecting PHP source files and manifest data via SSH. The command failed due to a syntax error in the shell script, but partial output revealed the core architecture involving a decoupled render cache and an Apache alias for assets.

## Facts
- The command failed with an error: "zsh:1: ==MANIFEST-SAMPLE=== not found" due to shell interpretation of the echo string.
- index.php reads design metadata from /beta/design/PanelWebcache/manifest.json.
- The system uses a render cache (/beta/design/PanelWebcache) instead of copying design files to the webroot.
- Thumbnails are served via an Apache Alias to /panels.
- An optional sidecar file /alpha/sites/cc/designs/estimate-data.json provides complexity estimates.
- The gallery includes a natural sort mechanism for design names.

## Concepts
- PHP render cache
- Apache Alias
- JSON manifest
- natural sort
- decoupled assets

## Files
- `/alpha/sites/cc/designs/index.php`
- `/beta/design/PanelWebcache/manifest.json`
- `/alpha/sites/cc/admin/admin-lib.php`

_Importance: 5 · Confidence: 1_
