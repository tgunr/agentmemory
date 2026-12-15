---
type: CommandRun
title: Search for desktop-build-stamp usage
description: grep search for desktop-build-stamp.json references
resource: agentmemory://observation/obs_mxnm3123_b9a0b814ef77
tags: ["build stamp", "file state management", "hermes_home", "commandrun"]
timestamp: 2026-12-14T18:34:02.139595+00:00
source: agentmemory
session_id: local-06fdd89d78b159caa562d2f3b85e0cd3621571e4b78fcccdd1cbe6157499a016
importance: 4
confidence: 1
---
# Summary

The agent performed a recursive grep search to identify all locations where the desktop build stamp file is referenced. This helps locate logic related to installation state, uninstallation, and bundle migration.

## Facts
- The string "desktop-build-stamp" is used to manage a JSON file in the hermes_home directory.
- References found in gui_uninstall.py, bundle_migration/launchers.py, and several test files.
- The file is located at `hermes_home / "desktop-build-stamp.json"`.

## Concepts
- build stamp
- file state management
- hermes_home

## Files
- `hermes_cli/gui_uninstall.py`
- `hermes_cli/bundle_migration/launchers.py`
- `tests/hermes_cli/test_bundle_migration.py`
- `tests/hermes_cli/test_gui_uninstall.py`
- `tests/hermes_cli/test_source_build.py`
- `tests/hermes_cli/test_gui_uninstall_retention.py`

_Importance: 4 · Confidence: 1_
