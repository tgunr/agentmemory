---
type: file_edit
title: Refactor manifest path to use single source of truth
description: Updating designs-index.php to use admin configuration
resource: agentmemory://observation/obs_mxoo8p9m_fdfb911b0e8b
tags: ["single source of truth", "PHP refactoring", "configuration management", "file_edit"]
timestamp: 2026-12-15T12:22:12.202714+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 6
confidence: 1
---
# Summary

The hardcoded manifest path in designs-index.php was replaced with a dynamic call to cc_designs_manifest_path(). This ensures the manifest path is managed centrally in admin/designs-paths.php.

## Facts
- Replaced hardcoded manifest path '/beta/design/PanelWebcache/manifest.json'
- Imported 'admin/designs-paths.php' via require_once
- Now uses 'cc_designs_manifest_path()' function to retrieve the manifest path

## Concepts
- single source of truth
- PHP refactoring
- configuration management

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/stage/designs-index.php`
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/stage/admin/designs-paths.php`

_Importance: 6 · Confidence: 1_
