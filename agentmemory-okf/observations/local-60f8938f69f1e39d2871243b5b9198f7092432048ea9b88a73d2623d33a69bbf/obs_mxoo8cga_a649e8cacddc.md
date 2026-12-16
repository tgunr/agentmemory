---
type: FileRead
title: Read admin-lib.php partial content
description: Inspecting utility functions in admin library
resource: agentmemory://observation/obs_mxoo8cga_a649e8cacddc
tags: ["path resolution", "URL parsing", "PHP file utilities", "fileread"]
timestamp: 2026-12-15T12:21:55.594962+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 3
confidence: 1
---
# Summary

The agent read a segment of `admin-lib.php` to understand how the system handles file path resolution and URL reference mapping. This is crucial for understanding how the admin interface interacts with the file system and site assets.

## Facts
- Function `cc_admin_file_info` maps site paths to physical files, with special handling for `/panels/` paths pointing to `/beta/design/PanelWebcache/`.
- Function `cc_admin_resolve_ref` resolves relative URLs to site-absolute paths, filtering out external protocols (http, https), data, mailto, tel, and javascript.
- The file `admin-lib.php` is 587 lines long.

## Concepts
- path resolution
- URL parsing
- PHP file utilities

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/stage/admin-lib.php`

_Importance: 3 · Confidence: 1_
