---
type: file_edit
title: Update admin-lib.php to include designs-paths.php
description: Patching library configuration and pathing
resource: agentmemory://observation/obs_mxoo8gh1_ac89ecca95d4
tags: ["PHP dependency management", "Path canonicalization", "Library configuration", "file_edit"]
timestamp: 2026-12-15T12:22:00.805149+00:00
source: agentmemory
session_id: local-60f8938f69f1e39d2871243b5b9198f7092432048ea9b88a73d2623d33a69bbf
importance: 5
confidence: 1
---
# Summary

The file admin-lib.php was patched to include the designs-paths.php dependency. This ensures that the Designs library paths are correctly initialized using canonical helper functions rather than hardcoded literals.

## Facts
- Added require_once __DIR__ . '/designs-paths.php' to admin-lib.php
- Added documentation note regarding canonical home for Designs library paths
- Instruction provided to use cc_designs_root() and cc_designs_manifest_path() instead of literal /beta/design paths

## Concepts
- PHP dependency management
- Path canonicalization
- Library configuration

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_a8e6443f/stage/admin-lib.php`

_Importance: 5 · Confidence: 1_
