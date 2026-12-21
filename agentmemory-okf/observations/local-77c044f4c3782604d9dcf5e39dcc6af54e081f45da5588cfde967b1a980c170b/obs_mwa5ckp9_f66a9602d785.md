---
type: CommandRun
title: Checked GitKraken version and git submodules
description: Terminal command gathered GitKraken version, Factor submodule status, and located .gitmodules files under home directory
resource: agentmemory://observation/obs_mwa5ckp9_f66a9602d785
tags: ["Git submodules", "GitKraken version check", "commandrun"]
timestamp: 2026-11-10T03:44:51.402725+00:00
source: agentmemory
session_id: local-77c044f4c3782604d9dcf5e39dcc6af54e081f45da5588cfde967b1a980c170b
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to check GitKraken version (12.6.2), verify whether ~/Factor uses git submodules (it does not), and enumerate .gitmodules files within depth 4 of the home directory while skipping common TCC-protected directories. Several .gitmodules files were discovered, including one in the MCP_Local/agentmemory repo.

## Facts
- GitKraken version is 12.6.2 (read from /Applications/GitKraken.app/Contents/Info.plist)
- ~/Factor has no .gitmodules file
- .gitmodules files found at: /Users/davec/usr/bin/zrepl-source/.gitmodules, /Users/davec/usr/.gitmodules, /Users/davec/.platformio/platforms/ststm32/.gitmodules, /Users/davec/MCP_Local/agentmemory/.gitmodules, /Users/davec/.hermes/.gitmodules
- One .gitmodules path under .platformio/packages was redacted for containing a secret

## Concepts
- Git submodules
- GitKraken version check

## Files
- `/Applications/GitKraken.app/Contents/Info.plist`
- `/Users/davec/MCP_Local/agentmemory/.gitmodules`
- `/Users/davec/.hermes/.gitmodules`
- `/Users/davec/usr/.gitmodules`
- `/Users/davec/usr/bin/zrepl-source/.gitmodules`
- `/Users/davec/.platformio/platforms/ststm32/.gitmodules`

_Importance: 3 · Confidence: 1_
