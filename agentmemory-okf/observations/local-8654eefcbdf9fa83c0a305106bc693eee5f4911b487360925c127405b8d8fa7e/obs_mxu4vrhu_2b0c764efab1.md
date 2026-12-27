---
type: CommandRun
title: Hermes CLI reminders command not found
description: Diagnostic check for hermes subcommand and desktop connection preferences
resource: agentmemory://observation/obs_mxu4vrhu_2b0c764efab1
tags: ["CLI command validation", "Hermes desktop application", "configuration file inspection", "commandrun"]
timestamp: 2026-12-19T08:06:52.914983+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 2
confidence: 1
---
# Summary

A terminal diagnostic command was executed to verify whether `hermes reminders` exists as a subcommand and to search for desktop connection settings in Hermes UI preferences. The `reminders` subcommand does not exist, and no relevant desktop connection preferences were found in the configuration file.

## Facts
- Command ran from /home/davec with exit code 0 and no error
- `hermes reminders` is not a valid hermes command; suggested running `hermes --help`
- No matches found for pickup_mac/pickupMac/peer in ~/.hermes/ui-preferences.json
- Command duration was 8648ms

## Concepts
- CLI command validation
- Hermes desktop application
- configuration file inspection

## Files
- `~/.hermes/ui-preferences.json`

_Importance: 2 · Confidence: 1_
