---
type: CommandRun
title: Inspect hermes project profiles (develop vs default)
description: terminal command checking hermes project details and HERMES_HOME in the shell
resource: agentmemory://observation/obs_mxyhlfv9_56cd0c09444b
tags: ["hermes project profiles", "HERMES_HOME", "terminal command execution", "commandrun"]
timestamp: 2026-12-22T09:13:50.997375+00:00
source: agentmemory
session_id: local-0ad6f475ac011bed4ea9d83ca9a9035df4f9327266e31a75c3efa22adec77a00
importance: 2
confidence: 1
---
# Summary

The agent inspected hermes project configurations to compare the develop profile's freefall project against the default profile's website project. The results clarify which working directories each profile points to and confirm the active HERMES_HOME. This helps disambiguate file locations when editing files under different profiles.

## Facts
- hermes -p develop project show freefall reports project "Freefall" with id p_6ba23579 and primary folder /Users/davec/Work/freefall
- The develop profile for freefall lists only /Users/davec/Work/freefall as a folder
- hermes -p default project show website reports project "WebSite" with id p_de24ddd0 and primary folder /Volumes/www
- The default profile for website lists folders /Volumes/www/html and /Volumes/design
- HERMES_HOME in the current shell is /Users/davec/.hermes/profiles/develop
- Command completed with exit code 0 and no errors

## Concepts
- hermes project profiles
- HERMES_HOME
- terminal command execution

## Files
- `/Users/davec/Work/freefall`
- `/Volumes/www`
- `/Volumes/www/html`
- `/Volumes/design`

_Importance: 2 · Confidence: 1_
