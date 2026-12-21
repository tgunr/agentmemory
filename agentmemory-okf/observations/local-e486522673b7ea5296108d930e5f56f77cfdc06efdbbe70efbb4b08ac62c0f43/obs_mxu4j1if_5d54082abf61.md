---
type: discovery
title: Hardcoded macOS paths found across Hermes scripts
description: grep audit of ~/.hermes/scripts and profiles/*/scripts for /Users/, /Volumes/, /opt/homebrew, launchctl, osascript
resource: agentmemory://observation/obs_mxu4j1if_5d54082abf61
tags: ["hardcoded paths", "macOS portability", "path parameterization", "Linux migration", "discovery"]
timestamp: 2026-12-19T07:56:59.367312+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 6
confidence: 1
---
# Summary

A portability audit grep found numerous Hermes scripts with hardcoded macOS filesystem paths (/Users/davec/..., /Volumes/AI/..., /opt/homebrew/bin/...) and macOS commands. The worst offender is migrate_mcp.py which hardcodes config, wrapper, binary, and server paths specific to a macOS machine. These must be parameterized or environment-variable-driven before the scripts can run reliably on Linux.

## Facts
- Command searched ~/.hermes/scripts and ~/.hermes/profiles/*/scripts for macOS-specific patterns: /Users/, /Volumes/, /opt/homebrew, launchctl, osascript
- 29+ script files matched, including migrate_mcp.py, git-auto-commit.py, homemade_downloader.py, grok_tag.py, unfinished_session_audit.py, deck_reminders_sync.py, hermes-okf-mirror.sh, guish.sh, swap-llamacpp-model.sh, mini-suspend.sh, mini-restore.sh, okf_to_agentmemory.py, webui-watchdog.sh, observation-count-report.py, sync-shared-skills.sh, homemadetools_scraper.py, webui-launch.py, remove_mcp_router.py, sdr_longtest_watch.sh, backup-check-monthly.py
- migrate_mcp.py contains hardcoded macOS paths on lines 2, 24, 40, 62, 85-86, 103-104 referencing /Users/davec/.hermes/config.yaml, /Volumes/AI/agentmemory-kilo-hooks/, /opt/homebrew/bin/browser-tools-mcp, /opt/homebrew/bin/node
- Output was truncated; full per-file hit list not captured
- These hardcoded paths break portability on Linux systems where /home/davec is the home directory

## Concepts
- hardcoded paths
- macOS portability
- path parameterization
- Linux migration

## Files
- `/home/davec/.hermes/scripts/migrate_mcp.py`
- `/home/davec/.hermes/scripts/git-auto-commit.py`
- `/home/davec/.hermes/scripts/homemade_downloader.py`
- `/home/davec/.hermes/scripts/grok_tag.py`
- `/home/davec/.hermes/scripts/unfinished_session_audit.py`
- `/home/davec/.hermes/scripts/deck_reminders_sync.py`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`
- `/home/davec/.hermes/scripts/guish.sh`
- `/home/davec/.hermes/scripts/swap-llamacpp-model.sh`
- `/home/davec/.hermes/scripts/mini-suspend.sh`
- `/home/davec/.hermes/scripts/mini-restore.sh`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/.hermes/scripts/webui-watchdog.sh`
- `/home/davec/.hermes/scripts/observation-count-report.py`
- `/home/davec/.hermes/scripts/sync-shared-skills.sh`
- `/home/davec/.hermes/scripts/homemadetools_scraper.py`
- `/home/davec/.hermes/scripts/webui-launch.py`
- `/home/davec/.hermes/scripts/remove_mcp_router.py`
- `/home/davec/.hermes/profiles/systems/scripts/sdr_longtest_watch.sh`
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 6 · Confidence: 1_
