---
type: Error
title: Browser execution failed: invalid Chrome executable path
description: browser_exec tool could not launch local Chrome on macOS
resource: agentmemory://observation/obs_mxuwwe4f_1708428e17c0
tags: ["browser automation", "executable path configuration", "Hermes Chromium", "error"]
timestamp: 2026-12-19T21:11:11.487111+00:00
source: agentmemory
session_id: local-9d73e9295fef7183660e453316dfc5568f785672cdb2115136067930a0afc792
importance: 4
confidence: 1
---
# Summary

The browser_exec tool failed before executing any code because the configured Chrome executable path points to a non-existent application bundle. The intended task was to inspect a signed-in Amazon page and save its HTML, but the local browser could not start. The error directs the user to correct the executable path, use Hermes's bundled Chromium, or switch backends.

## Facts
- browser_exec returned is_error: true, status "error", duration 172ms
- browser.executable_path is set to /Applications/Google Chrome.app/Contents/MacOS/Google Chrome, which does not exist on this machine
- Error suggests fixing the path, clearing it to use Hermes's Chromium, running `hermes tools` → Browser Automation, or switching backends
- Intended code: open Amazon CSS homepage, extract HTML, count sign-in elements, save to amz-signed-in.html
- Tool call was local: true; no browser automation or file writing occurred

## Concepts
- browser automation
- executable path configuration
- Hermes Chromium

_Importance: 4 · Confidence: 1_
