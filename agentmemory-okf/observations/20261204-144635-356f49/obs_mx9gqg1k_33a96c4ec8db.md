---
type: CommandRun
title: Checked GEOS and shapely availability locally and via SSH
description: Ran Python ctypes/glob checks on localhost and remote host 10.1.2.1
resource: agentmemory://observation/obs_mx9gqg1k_33a96c4ec8db
tags: ["GEOS library", "shapely Python package", "ctypes.util.find_library", "SSH remote environment check", "commandrun"]
timestamp: 2026-12-04T20:55:30.488806+00:00
source: agentmemory
session_id: 20261204_144635_356f49
importance: 5
confidence: 1
---
# Summary

Executed a diagnostic command to locate the GEOS C library and shapely Python package both locally and on remote host 10.1.2.1 via SSH. Locally, geos_c is absent but shapely 2.1.0 is installed under Homebrew Python 3.11. Remotely, geos_c is also absent and none of the discovered Python environments (confluence-cli, panelrender-venv, arm-chroot) have shapely available, indicating a missing spatial dependency on the remote system.

## Facts
- Local geos_c library not found via ctypes.util.find_library
- Local shapely 2.1.0 found at /opt/homebrew/lib/python3.11/site-packages/shapely
- Remote geos_c library not found via ctypes.util.find_library
- Remote Python environments checked: /opt/confluence-cli/bin/python3.11, /opt/panelrender-venv/bin/python3.13, /opt/arm-chroot/bin/python3.11
- None of the remote Python environments have shapely installed (all returned False)
- arm-chroot config binaries returned usage errors instead of import results
- Command exit code 0, duration 1459 ms, auto-approved via saved 'always' approval

## Concepts
- GEOS library
- shapely Python package
- ctypes.util.find_library
- SSH remote environment check

## Files
- `/opt/homebrew/lib/python3.11/site-packages/shapely`
- `/opt/confluence-cli/bin/python3.11`
- `/opt/panelrender-venv/bin/python3.13`
- `/opt/arm-chroot/bin/python3.11`

_Importance: 5 · Confidence: 1_
