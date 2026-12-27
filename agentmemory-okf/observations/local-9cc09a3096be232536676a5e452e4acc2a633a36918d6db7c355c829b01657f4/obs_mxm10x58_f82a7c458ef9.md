---
type: Error
title: Chrome headless screenshot failed with Bus error
description: Failed to capture carltoncrafted.com and crop screenshot with PIL
resource: agentmemory://observation/obs_mxm10x58_f82a7c458ef9
tags: ["headless Chrome", "screenshot automation", "PIL image cropping", "Bus error", "error"]
timestamp: 2026-12-13T15:56:45.644764+00:00
source: agentmemory
session_id: local-9cc09a3096be232536676a5e452e4acc2a633a36918d6db7c355c829b01657f4
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to capture a full-page screenshot of carltoncrafted.com using headless Chrome and then crop it with PIL into two JPEG files. Chrome crashed with a Bus error (signal 10) before producing the screenshot, so the subsequent PIL step failed with FileNotFoundError because /tmp/atomm/home2.png did not exist. The entire command chain exited with code 1.

## Facts
- Chrome headless command exited with "Bus error: 10" before producing any output
- Screenshot file /tmp/atomm/home2.png was never created due to Chrome crash
- PIL Image.open raised FileNotFoundError for /tmp/atomm/home2.png
- Command intended to crop image into home2_top.jpg (0-1700px) and home2_bot.jpg (1500-3400px)
- Target URL: https://carltoncrafted.com/?v=3
- Python 3.14 environment at /Users/davec/.hermes/installs/977a2b64e85cdb79/environments/da709b325bb848bab10420736013e655/venv
- Exit code: 1, duration: 1913ms

## Concepts
- headless Chrome
- screenshot automation
- PIL image cropping
- Bus error

## Files
- `/tmp/atomm/home2.png`
- `/tmp/atomm/home2_top.jpg`
- `/tmp/atomm/home2_bot.jpg`

_Importance: 4 · Confidence: 1_
