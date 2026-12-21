---
type: CommandRun
title: Found hardcoded macOS paths in Hermes scripts
description: Searched ~/.hermes/scripts and profiles for /Users/, /Volumes/, /opt/homebrew, launchctl, osascript
resource: agentmemory://observation/obs_mxu4iwum_156e090900b9
tags: ["hardcoded paths", "macOS path migration", "configuration portability", "commandrun"]
timestamp: 2026-12-19T07:56:53.326550+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A grep search revealed multiple hardcoded macOS-specific paths in Hermes configuration scripts, particularly migrate_mcp.py which references /Users/davec/, /Volumes/AI/, and /opt/homebrew/ paths for MCP servers and tools. The current environment is Linux (/home/davec), suggesting these configurations need path migration or abstraction to be portable across operating systems.

## Facts
- Command searched ~/.hermes/scripts and ~/.hermes/profiles/*/scripts excluding .bak files
- migrate_mcp.py contains macOS paths at lines 2, 24, 40, 62, 85-86, 103-104, 111
- Hardcoded paths include /Users/davec/.hermes/config.yaml, /Volumes/AI/agentmemory-kilo-hooks/agentmemory-wrapper.sh, /Users/davec/.local/bin/basic-memory
- Additional paths reference /opt/homebrew/bin/browser-tools-mcp, /opt/homebrew/bin/node, /opt/homebrew/Caskroom/miniconda/base/bin/python3
- git-auto-commit.py and git-auto-commit.log also reference /Users/davec/.startup and /Users/davec/.hermes
- Current environment is /home/davec (Linux), indicating these configs originated on macOS

## Concepts
- hardcoded paths
- macOS path migration
- configuration portability

## Files
- `/home/davec/.hermes/scripts/migrate_mcp.py`
- `/home/davec/.hermes/scripts/git-auto-commit.py`
- `/home/davec/.hermes/scripts/.git-auto-commit/git-auto-commit.log`

_Importance: 5 · Confidence: 1_
