---
type: CommandRun
title: List hermes panel audit temp files
description: Terminal command in /Volumes/www listing /tmp/hermes*panel* and /tmp/*audit* artifacts
resource: agentmemory://observation/obs_mx9jm877_e6690d346eda
tags: ["temporary file audit", "file listing", "hermes panel verification", "commandrun"]
timestamp: 2026-12-04T22:16:12.547873+00:00
source: agentmemory
session_id: 20261204_161600_762e10
importance: 3
confidence: 1
---
# Summary

A terminal command listed temporary directories under /tmp related to hermes panel verification and audit artifacts. The output reveals Python rendering scripts, PHP files, a JSON manifest, integration notes, and git bundle repositories, suggesting an audit or verification workflow for panel rendering was recently active.

## Facts
- Command: pwd; /bin/ls -lt /tmp/hermes*panel* /tmp/*audit* 2>/dev/null
- Working directory: /Volumes/www
- Found Python scripts: hermes-verify-panel-audit-dxf-check.py, hermes-verify-panel-audit-dxf.py, hermes-verify-panel-audit-dxf-tests.py
- Found git-related dirs: hermes-verify-panel-git.hNcyOZAs (repo.git, source.bundle), hermes-verify-panel-git.Z0y0TtEY
- Found /tmp/hermes-verify-panel-audit/: tagged-integration-notes.md, gallery-tagged.php, apply_finder_red.py, renderer-tagged.py, manifest-snapshot.json, index.php, render_panels.py
- Exit code 0, no error

## Concepts
- temporary file audit
- file listing
- hermes panel verification

## Files
- `/Volumes/www`
- `/tmp/hermes-verify-panel-audit/`
- `/tmp/hermes-verify-panel-git.hNcyOZAs/`

_Importance: 3 · Confidence: 1_
