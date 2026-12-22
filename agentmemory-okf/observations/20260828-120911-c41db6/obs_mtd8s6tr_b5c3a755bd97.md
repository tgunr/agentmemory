---
type: CommandRun
title: Attempted Hermes app asar extraction failed - asar CLI missing
description: Kill Hermes process, extract app.asar, grep for debug strings
resource: agentmemory://observation/obs_mtd8s6tr_b5c3a755bd97
tags: ["asar archive extraction", "Electron app debugging", "Hermes desktop app", "commandrun"]
timestamp: 2026-08-28T17:45:10.284533+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to kill a running Hermes desktop app process and extract its app.asar to /tmp/hb-extract for inspection. The extraction failed because the asar CLI was not installed, so no debug strings were found in the extracted assets. The command was flagged for a delete operation in a root path and auto-approved by smart approval.

## Facts
- Command killed Hermes process via pgrep and kill if running
- Target asar: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar
- Extraction target: /tmp/hb-extract
- asar: command not found - extraction failed
- Searched for debug strings: GW-MOUNT-HERE, TEST-SWITCHER-BUTTON, NESTED-PLACEHOLDER
- Also searched index-*.js for: GW-MOUNT-HERE, connection-switcher, pb-1.5 pt-0.5
- No matches found because extraction did not occur
- Exit code: 0
- Command was flagged (delete in root path) and auto-approved by smart approval

## Concepts
- asar archive extraction
- Electron app debugging
- Hermes desktop app

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/Resources/app.asar`
- `/tmp/hb-extract`

_Importance: 4 · Confidence: 1_
