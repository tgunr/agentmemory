---
type: CommandRun
title: Check installed browsers and recent download zips
description: Terminal command listing /Applications apps and ~/Downloads/*.zip files
resource: agentmemory://observation/obs_mti5fmwt_f6b74aa43908
tags: ["terminal command", "filesystem listing", "browser installation check", "commandrun"]
timestamp: 2026-09-01T04:10:16.633898+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 2
confidence: 1
---
# Summary

Ran a terminal command to verify which browsers are installed and to list the most recent zip files in the user's Downloads folder. Chrome and Safari are confirmed installed, while Arc is absent. Several zip files were found, with secret portions of filenames redacted.

## Facts
- Google Chrome.app and Safari.app are installed at /Applications/; Arc.app is not present
- Five recent zip files exist in /Users/davec/Downloads/, with filenames partially redacted
- Command exited with code 0 and produced no errors

## Concepts
- terminal command
- filesystem listing
- browser installation check

## Files
- `/Applications/Google Chrome.app`
- `/Applications/Safari.app`
- `/Users/davec/Downloads/*.zip`

_Importance: 2 · Confidence: 1_
