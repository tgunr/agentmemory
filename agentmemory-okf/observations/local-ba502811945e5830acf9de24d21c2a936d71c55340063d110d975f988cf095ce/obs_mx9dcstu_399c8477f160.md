---
type: CommandRun
title: Captured unchanged solid preview baseline via browser_exec
description: Session: carlton-stage-regression
resource: agentmemory://observation/obs_mx9dcstu_399c8477f160
tags: ["browser automation", "JavaScript execution", "canvas pixel hashing", "visual regression testing", "preview baseline capture", "commandrun"]
timestamp: 2026-12-04T19:20:55.026784+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed JavaScript in a browser session to capture a baseline hash of the solid-style design preview. The script selected the solid grid style, waited for rendering, then computed an FNV-1a hash of the canvas pixel data. Result confirms the preview is an "Approximate inlay preview" with hash 636904898 at 400x786 resolution, serving as a reference for visual regression comparison.

## Facts
- Tool: browser_exec, tool_call_id: call_sQoB47nkSTG12Za8QTgZgp6i
- Session: carlton-stage-regression, task_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
- JavaScript clicked input[name=grid-style][value=solid], waited 6s, then hashed canvas pixel data
- Preview status: Approximate inlay preview, hash: 636904898, canvas size: [400, 786]
- Execution duration: 6373ms, exit code 0, no error
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- JavaScript execution
- canvas pixel hashing
- visual regression testing
- preview baseline capture

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
