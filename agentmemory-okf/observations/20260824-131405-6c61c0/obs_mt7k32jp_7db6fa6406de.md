---
type: Observation
title: Failed SOM screen capture of app 'Hermes' (0x0, no elements)
description: computer_use capture with app=Hermes, mode=som returned an empty screen and a hint to call list_apps
resource: agentmemory://observation/obs_mt7k32jp_7db6fa6406de
tags: ["computer_use", "set-of-marks (SOM) screen capture", "app discovery via list_apps", "macOS localized app names / bundle IDs", "screen automation", "observation"]
timestamp: 2026-08-24T18:14:56.675735+00:00
source: agentmemory
session_id: 20260824_131405_6c61c0
importance: 2
confidence: 1
---
# Summary

The agent tried to capture the Hermes application in set-of-marks mode, but the screenshot came back blank at 0x0 with no matched window and no elements, meaning the app either was not running, not on screen, or not reachable under the name 'Hermes'. This blocked any screen-based interaction, so the next action should be app discovery via list_apps to get the correct name or bundle ID.

## Facts
- computer_use action=capture with app='Hermes' and mode='som' returned width=0, height=0, app='', window_title="<no on-screen window matched app='Hermes'; call list_apps to see available app names or bundle IDs...">
- Elements array was empty with total_elements=0, i.e. zero interactable elements detected
- Tool guidance states macOS reports localized app names (e.g. '計算機' instead of 'Calculator'), and some Linux/Qt apps only resolve via list_apps metadata
- Recommended next step is to call list_apps to enumerate available app names or bundle IDs before retrying the capture

## Concepts
- computer_use
- set-of-marks (SOM) screen capture
- app discovery via list_apps
- macOS localized app names / bundle IDs
- screen automation

_Importance: 2 · Confidence: 1_
