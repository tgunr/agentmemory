---
type: Search
title: Discover Hermes config and JSON files
description: Ran find command to locate config.yaml, config.yml, and *.json under ~/.hermes
resource: agentmemory://observation/obs_mtk46s9m_62c831dd3ab2
tags: ["file system search", "Hermes configuration", "JSON configuration files", "ファイルシステム検索", "search"]
timestamp: 2026-09-02T13:10:56.401772+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 3
confidence: 1
---
# Summary

A terminal search was executed to inventory configuration and JSON files in the Hermes directory. The command successfully enumerated many JSON configuration files, package manifests, and cache artifacts, revealing the Hermes directory structure but showing no YAML config files in the truncated output.

## Facts
- Command: find ~/.hermes -maxdepth 4 -type f \( -name 'config.yaml' -o -name 'config.yml' -o -name '*.json' \) | sort | sed 's#^#FILE #'
- Output truncated but lists numerous JSON files under /Users/davec/.hermes/
- Notable files include agent-manager.json, package.json, auth.json, bot_relay/roster.json
- Multiple cache JSON files present under cache/computer_use/ and cache/ subdirectories
- node_modules present under .kilo/ subdirectory with many package.json files
- No config.yaml or config.yml files appeared in the visible output

## Concepts
- file system search
- Hermes configuration
- JSON configuration files
- ファイルシステム検索

## Files
- `/Users/davec/.hermes/.kilo/agent-manager.json`
- `/Users/davec/.hermes/auth.json`
- `/Users/davec/.hermes/bot_relay/roster.json`
- `/Users/davec/.hermes/.kilo/package.json`

_Importance: 3 · Confidence: 1_
