---
type: CommandRun
title: Investigated Hermes desktop app data dirs and listening ports
description: macOS terminal discovery of Electron app storage and active processes
resource: agentmemory://observation/obs_mtydzos7_161b5b8cbdb6
tags: ["Electron app data directory", "macOS Application Support", "desktop app companion process", "listening ports investigation", "commandrun"]
timestamp: 2026-09-12T12:54:07.902802+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

Ran a terminal command to locate Hermes desktop application data directories and identify related listening processes. Confirmed the Electron app's Application Support folder and CrashReporter plists tied to a specific UUID, and mapped active node/python listeners that may correspond to the desktop companion service.

## Facts
- Hermes desktop app data directory exists at /Users/davec/Library/Application Support/Hermes
- Electron app UUID identified: 8F70CE58-3BC3-5998-9C3B-27794EE41132
- CrashReporter plists found for Hermes, Hermes Helper (Renderer), and hermes-webui-desktop-companion-pet
- Node process PID 13725 listening on TCP 127.0.0.1:3113
- Node process PID 59444 listening on TCP *:8443
- Multiple Python processes listening on ports 5001, 8787, 22222, 52300, 53843

## Concepts
- Electron app data directory
- macOS Application Support
- desktop app companion process
- listening ports investigation

## Files
- `/Users/davec/Library/Application Support/Hermes`
- `/Users/davec/Library/Application Support/CrashReporter/hermes-webui-desktop-companion-pet_8F70CE58-3BC3-5998-9C3B-27794EE41132.plist`
- `/Users/davec/Library/Application Support/CrashReporter/Hermes Helper (Renderer)_8F70CE58-3BC3-5998-9C3B-27794EE41132.plist`
- `/Users/davec/Library/Application Support/CrashReporter/Hermes_8F70CE58-3BC3-5998-9C3B-27794EE41132.plist`

_Importance: 5 · Confidence: 1_
