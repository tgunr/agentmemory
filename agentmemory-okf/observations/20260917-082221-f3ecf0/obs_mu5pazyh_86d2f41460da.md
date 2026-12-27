---
type: CommandRun
title: Detected macOS Google Chrome executable path
description: Terminal check for available Chrome/Chromium browser binaries
resource: agentmemory://observation/obs_mu5pazyh_86d2f41460da
tags: ["Chrome executable detection", "macOS application bundle", "commandrun"]
timestamp: 2026-09-17T15:45:14.628542+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 2
confidence: 1
---
# Summary

The terminal command checked for common Chrome/Chromium executable names and app bundle binaries. It found only the macOS Google Chrome application binary, useful for locating a Chrome executable for automation or testing.

## Facts
- No google-chrome, chromium, chromium-browser, or chrome executable was found on PATH.
- /Applications/Google Chrome.app/Contents/MacOS/Google Chrome exists and was returned by the ls check.
- The check for /Applications/Chromium.app/Contents/MacOS/Chromium produced no output.

## Concepts
- Chrome executable detection
- macOS application bundle

## Files
- `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`

_Importance: 2 · Confidence: 1_
