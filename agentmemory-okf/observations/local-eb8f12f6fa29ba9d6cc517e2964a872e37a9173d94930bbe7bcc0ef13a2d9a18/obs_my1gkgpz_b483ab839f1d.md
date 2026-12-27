---
type: CommandRun
title: Check Google Chrome installation and running processes on macOS
description: terminal command verifying Chrome binary, version, and active processes
resource: agentmemory://observation/obs_my1gkgpz_b483ab839f1d
tags: ["Chrome browser automation", "macOS process inspection", "Chrome version 159.0.8154.110", "commandrun"]
timestamp: 2026-12-24T11:08:24.359372+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

The agent ran a terminal command to verify Google Chrome is installed and currently running on macOS. The check confirmed the Chrome binary and multiple helper processes for version 159.0.8154.110 are active, which is relevant context for browser automation or debugging tasks.

## Facts
- Chrome binary exists at /Applications/Google Chrome.app/Contents/MacOS/Google Chrome (executable, 349152 bytes, dated Dec 21 16:29)
- Chrome main process is running with PID 930, version 159.0.8154.110
- Running helper processes include chrome_crashpad_handler and Google Chrome Helper (Aperitif) GPU process under /Applications/Google Chrome.app/Contents/Frameworks/Google Chrome Framework.framework/Versions/159.0.8154.110/Helpers/
- /Applications also contains Safari.app, Dark Reader for Safari.app, The Unarchiver.app, and a Safari Extensions directory
- Command exit code 0 with no error output

## Concepts
- Chrome browser automation
- macOS process inspection
- Chrome version 159.0.8154.110

## Files
- `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`
- `/Applications/Google Chrome.app/Contents/Frameworks/Google Chrome Framework.framework/Versions/159.0.8154.110/Helpers/chrome_crashpad_handler`
- `/Applications/Google Chrome.app/Contents/Frameworks/Google Chrome Framework.framework/Versions/159.0.8154.110/Helpers/Google Chrome Helper (Aperitif).app/Contents/MacOS/Google Chrome Helper (Aperitif)`

_Importance: 3 · Confidence: 1_
