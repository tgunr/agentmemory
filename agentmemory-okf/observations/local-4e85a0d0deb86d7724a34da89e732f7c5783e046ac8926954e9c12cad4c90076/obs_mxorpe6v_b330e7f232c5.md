---
type: CommandRun
title: Inspect TCC Permissions
description: Querying macOS Transparency, Consent, and Control database
resource: agentmemory://observation/obs_mxorpe6v_b330e7f232c5
tags: ["macOS TCC", "Transparency, Consent, and Control", "SQLite", "SystemPolicyAllFiles", "Accessibility permissions", "commandrun"]
timestamp: 2026-12-15T13:59:09.847492+00:00
source: agentmemory
session_id: local-4e85a0d0deb86d7724a34da89e732f7c5783e046ac8926954e9c12cad4c90076
importance: 5
confidence: 1
---
# Summary

The command attempted to audit TCC permissions for services related to 'categorize' and 'Speech'. While the user-level database failed to open, the system-level database revealed active permissions for the Categorize Panel application, including Accessibility and Full Disk Access.

## Facts
- User TCC database at ~/Library/Application Support/com.apple.TCC/TCC.db was inaccessible.
- System TCC database at /Library/Application Support/com.apple.TCC/TCC.db contains permissions for 'Categorize Panel.app' and 'com.davec.categorize-panel-voice'.
- Permissions found include SystemPolicyAllFiles (Full Disk Access), PostEvent, and Accessibility for the categorize-panel-voice client.

## Concepts
- macOS TCC
- Transparency, Consent, and Control
- SQLite
- SystemPolicyAllFiles
- Accessibility permissions

## Files
- `/Library/Application Support/com.apple.TCC/TCC.db`
- `~/Library/Application Support/com.apple.TCC/TCC.db`

_Importance: 5 · Confidence: 1_
