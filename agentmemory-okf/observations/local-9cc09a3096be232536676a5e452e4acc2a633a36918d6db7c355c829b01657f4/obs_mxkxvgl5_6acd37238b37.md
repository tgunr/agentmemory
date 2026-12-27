---
type: CommandRun
title: Headless Chrome screenshot and PIL dimension check
description: Captured carltoncrafted.com at 500x3400 and verified output image sizes
resource: agentmemory://observation/obs_mxkxvgl5_6acd37238b37
tags: ["headless Chrome", "screenshot automation", "PIL image processing", "mobile viewport testing", "commandrun"]
timestamp: 2026-12-12T21:40:45.881519+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 3
confidence: 1
---
# Summary

A headless Chrome instance captured a full-page screenshot of carltoncrafted.com at viewport 500x3400, saving to /tmp/atomm/home_m500.png. A Python PIL check confirmed the new file measures 500x3400 while an existing comparison file /tmp/atomm/home_m.png measures 390x3200. The command completed successfully after approximately 81.5 seconds.

## Facts
- Ran Chrome headless with --disable-gpu --hide-scrollbars --window-size=500,3400 against https://carltoncrafted.com/?cb=5
- Screenshot saved to /tmp/atomm/home_m500.png
- Python PIL confirmed /tmp/atomm/home_m.png is (390, 3200) and /tmp/atomm/home_m500.png is (500, 3400)
- Command completed with exit code 0, no error, duration 81510ms

## Concepts
- headless Chrome
- screenshot automation
- PIL image processing
- mobile viewport testing

## Files
- `/tmp/atomm/home_m500.png`
- `/tmp/atomm/home_m.png`

_Importance: 3 · Confidence: 1_
