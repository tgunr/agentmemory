---
type: CommandRun
title: Browser exec verified gold preview brightness regression
description: carlton-stage-regression session, 13411ms, no errors
resource: agentmemory://observation/obs_mx9dilhr_d24b65e4da36
tags: ["visual regression testing", "browser automation", "Chrome DevTools Protocol", "gold preview brightness regression", "commandrun"]
timestamp: 2026-12-04T19:25:25.455480+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed JavaScript via browser automation to test gold preview brightness without lighting the background. Verified grayscale ramp monotonicity and off-white background rendering, both returning Gold preview status with expected gold RGB values.

## Facts
- Tool: browser_exec, session: carlton-stage-regression, task_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
- Grayscale ramp test: status Gold preview; white [0,0,0,255], faint [127,101,27,255], mid [222,180,55,255], black [255,207,64,255], monotonic: True
- Off-white background test: background [0,0,0,255], line [254,206,64,255], status Gold preview
- Exit code 0, success true, duration 13411ms

## Concepts
- visual regression testing
- browser automation
- Chrome DevTools Protocol
- gold preview brightness regression

## Files
- `http://127.0.0.1:18753/Floral.html`

_Importance: 5 · Confidence: 1_
