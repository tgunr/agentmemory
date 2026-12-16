---
type: file_edit
title: Update PanelWebcache path logic
description: Refactoring hardcoded path to use cc_designs_manifest_path()
resource: agentmemory://observation/obs_mxoo8jyb_c5aa210d7e9e
tags: ["dynamic path resolution", "PHP string manipulation", "path mapping", "file_edit"]
timestamp: 2026-12-15T12:22:05.315255+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 6
confidence: 1
---
# Summary

The hardcoded design cache path in admin-lib.php was updated to be dynamic. This ensures the panel webcache path is correctly derived from the design manifest location instead of a static beta directory.

## Facts
- Replaced hardcoded '/beta/design/PanelWebcache/' with dynamic path using dirname(cc_designs_manifest_path())
- The mapping logic still utilizes substr($sitePath, strlen('/panels/')) to derive the relative path
- Modification is applied to the admin library core logic

## Concepts
- dynamic path resolution
- PHP string manipulation
- path mapping

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/stage/admin-lib.php`

_Importance: 6 · Confidence: 1_
