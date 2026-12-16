---
type: CommandRun
title: Remote reconnaissance via SSH
description: Exploring /tmp and searching for config files on remote host 10.1.2.1
resource: agentmemory://observation/obs_mxotd2au_38abc265872d
tags: ["remote reconnaissance", "SSH command execution", "sensitive file discovery", "configuration backup exposure", "commandrun"]
timestamp: 2026-12-15T14:45:33.798080+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The user performed remote reconnaissance on the target server to identify configuration files and sensitive backups. The presence of multiple .bak files in /tmp suggests a history of manual edits or temporary file residue that could contain credentials.

## Facts
- Executed SSH command to list /tmp and find config.php files on 10.1.2.1
- /tmp contains numerous backup files (.bak) and script files (.php, .js, .py, .jar)
- Found potential configuration files: /tmp/config.php.keep2 and /tmp/config.php
- Detected multiple backup versions of admin and auth libraries (e.g., admin-lib.php.bak, auth-lib.php.bak)
- File ownership varies between root and www-data in /tmp

## Concepts
- remote reconnaissance
- SSH command execution
- sensitive file discovery
- configuration backup exposure

## Files
- `/tmp/config.php`
- `/tmp/config.php.keep2`

_Importance: 5 · Confidence: 1_
