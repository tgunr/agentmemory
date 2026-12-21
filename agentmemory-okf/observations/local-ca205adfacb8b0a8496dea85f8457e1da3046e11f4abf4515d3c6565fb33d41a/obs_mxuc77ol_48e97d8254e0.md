---
type: Search
title: macOS-specific paths found across Hermes scripts
description: Searched 10 scripts for hardcoded macOS paths and macOS-only commands
resource: agentmemory://observation/obs_mxuc77ol_48e97d8254e0
tags: ["hardcoded macOS paths", "osascript", "launchctl", "path abstraction", "スクリプト移植", "search"]
timestamp: 2026-12-19T11:31:44.421709+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 5
confidence: 1
---
# Summary

A grep search across Hermes scripts and profile scripts revealed widespread hardcoded macOS-specific paths (/Users, /Volumes, /opt/homebrew, /Applications) and macOS-only commands (osascript, launchctl). This indicates these scripts are tightly coupled to a specific macOS machine and would require path substitution or abstraction to run on Linux or other environments. The finding matters for any porting, containerization, or multi-machine deployment effort.

## Facts
- Command searched for '/Users/', '/Volumes/', '/opt/homebrew', '/Applications/', 'launchctl', 'osascript' in .hermes scripts and profiles
- migrate_mcp.py contains macOS paths: /Users/davec/.hermes/config.yaml, /Volumes/AI/agentmemory-kilo-hooks/, /opt/homebrew/bin/browser-tools-mcp, /Applications/iMCP.app/, /opt/homebrew/bin/node, /opt/homebrew/Caskroom/miniconda/base/bin/python3
- remove_mcp_router.py hardcodes /Users/davec/.hermes/config.yaml
- okf_to_agentmemory.py references launchctl for agentmemory
- grok_tag.py references /Users/davec/Documents/Recipes
- homemadetools_scraper.py and homemade_downloader.py both use /Volumes/design/Tools as DEST
- unfinished_session_audit.py heavily uses osascript for macOS Reminders integration
- sync-shared-skills.sh references SMB mount /Volumes/alpha/sources
- backup-check-monthly.py uses osascript (/usr/bin/osascript) and launchctl asuser for sticky GUI alerts
- sdr_longtest_watch.sh uses nohup osascript -e for critical display alerts

## Concepts
- hardcoded macOS paths
- osascript
- launchctl
- path abstraction
- スクリプト移植

## Files
- `/home/davec/.hermes/scripts/migrate_mcp.py`
- `/home/davec/.hermes/scripts/remove_mcp_router.py`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/.hermes/scripts/grok_tag.py`
- `/home/davec/.hermes/scripts/homemadetools_scraper.py`
- `/home/davec/.hermes/scripts/homemade_downloader.py`
- `/home/davec/.hermes/scripts/unfinished_session_audit.py`
- `/home/davec/.hermes/scripts/sync-shared-skills.sh`
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`
- `/home/davec/.hermes/profiles/systems/scripts/sdr_longtest_watch.sh`

_Importance: 5 · Confidence: 1_
