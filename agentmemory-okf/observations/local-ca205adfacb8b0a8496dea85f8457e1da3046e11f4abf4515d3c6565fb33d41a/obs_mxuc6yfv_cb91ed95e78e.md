---
type: Search
title: macOS-specific path references found in Hermes scripts
description: grep for /Users/, /Volumes/, /opt/homebrew, /Applications/, launchctl, osascript across ~/.hermes scripts
resource: agentmemory://observation/obs_mxuc6yfv_cb91ed95e78e
tags: ["grep pattern search", "macOS paths", "platform-specific scripts", "スクリプトのクロスプラットフォーム互換性", "search"]
timestamp: 2026-12-19T11:31:32.443622+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 5
confidence: 1
---
# Summary

A terminal grep search identified macOS-specific filesystem paths (/Users/, /Volumes/, /opt/homebrew, /Applications/) and macOS commands (launchctl, osascript) referenced across multiple Hermes automation scripts. The scripts appear to run on a Linux system (/home/davec) but contain macOS-centric references, suggesting potential cross-platform compatibility issues or leftover macOS-specific logic that may need review or migration.

## Facts
- Command searched ~/.hermes/scripts and ~/.hermes/profiles/*/scripts for macOS-specific paths and commands in .sh, .py, .bash files
- Top hit: /home/davec/.hermes/scripts/migrate_mcp.py with 11 matches
- Second: /home/davec/.hermes/scripts/unfinished_session_audit.py with 8 matches
- Third: /home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py with 6 matches
- Seven additional files with 1 match each: sync-shared-skills.sh, remove_mcp_router.py, okf_to_agentmemory.py, homemadetools_scraper.py, homemade_downloader.py, grok_tag.py, sdr_longtest_watch.sh
- Command exit code 0, duration 4103ms, no error
- Search excluded .git-auto-commit/ directories

## Concepts
- grep pattern search
- macOS paths
- platform-specific scripts
- スクリプトのクロスプラットフォーム互換性

## Files
- `/home/davec/.hermes/scripts/migrate_mcp.py`
- `/home/davec/.hermes/scripts/unfinished_session_audit.py`
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`
- `/home/davec/.hermes/scripts/sync-shared-skills.sh`
- `/home/davec/.hermes/scripts/remove_mcp_router.py`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/.hermes/scripts/homemadetools_scraper.py`
- `/home/davec/.hermes/scripts/homemade_downloader.py`
- `/home/davec/.hermes/scripts/grok_tag.py`
- `/home/davec/.hermes/profiles/systems/scripts/sdr_longtest_watch.sh`

_Importance: 5 · Confidence: 1_
