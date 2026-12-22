---
type: CommandRun
title: Found macOS-specific paths in Hermes scripts
description: Searched ~/.hermes/scripts and profiles for macOS-only patterns
resource: agentmemory://observation/obs_mxw14qav_17c69be1471b
tags: ["macOS-specific hardcoded paths", "osascript AppleScript integration", "launchctl service management", "Linux portability migration", "スクリプト移植 (script porting)", "commandrun"]
timestamp: 2026-12-20T15:57:25.159048+00:00
source: agentmemory
session_id: local-ca205adfacb8b0a8496dea85f8457e1da3046e11f4abf4515d3c6565fb33d41a
importance: 6
confidence: 1
---
# Summary

A grep command searched Hermes script directories for macOS-specific patterns and found widespread hardcoded macOS paths across Python and shell scripts. migrate_mcp.py has the most occurrences with paths under /Users/, /Volumes/, /opt/homebrew/, and /Applications/. Several scripts rely on macOS-only features like osascript (AppleScript) and launchctl. This indicates the scripts are not portable to the current Linux environment (/home/davec) without modification, suggesting a migration or porting effort is underway.

## Facts
- Command searched ~/.hermes/scripts and ~/.hermes/profiles/*/scripts for /Users/, /Volumes/, /opt/homebrew, /Applications/, launchctl, osascript patterns
- migrate_mcp.py contains hardcoded macOS paths including /Users/davec/.hermes/config.yaml, /Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh, /opt/homebrew/bin/browser-tools-mcp, /Applications/iMCP.app/Contents/MacOS/imcp-server
- unfinished_session_audit.py uses osascript (AppleScript) for Reminders integration and environment variable inheritance
- okf_to_agentmemory.py requires launchctl to check agentmemory service status
- Multiple scripts reference /Volumes/design/Tools as DEST_DIR/DEST
- remove_mcp_router.py performs file operations on /Users/davec/.hermes/config.yaml
- sdr_longtest_watch.sh uses osascript to display macOS alerts
- Command completed in 5960ms with status ok, no errors
- Current environment is /home/davec (Linux), indicating potential porting/migration context

## Concepts
- macOS-specific hardcoded paths
- osascript AppleScript integration
- launchctl service management
- Linux portability migration
- スクリプト移植 (script porting)

## Files
- `/home/davec/.hermes/scripts/migrate_mcp.py`
- `/home/davec/.hermes/scripts/unfinished_session_audit.py`
- `/home/davec/.hermes/scripts/okf_to_agentmemory.py`
- `/home/davec/.hermes/scripts/homemade_downloader.py`
- `/home/davec/.hermes/scripts/grok_tag.py`
- `/home/davec/.hermes/scripts/sync-shared-skills.sh`
- `/home/davec/.hermes/scripts/homemadetools_scraper.py`
- `/home/davec/.hermes/scripts/remove_mcp_router.py`
- `/home/davec/.hermes/profiles/systems/scripts/sdr_longtest_watch.sh`
- `/home/davec/.hermes/profiles/systems/scripts/backup-check-monthly.py`

_Importance: 6 · Confidence: 1_
