---
type: CommandRun
title: Browser regression test for solid inlay preview
description: browser_exec via carlton-stage-regression session
resource: agentmemory://observation/obs_mx98lu9a_70aea1d268a3
tags: ["browser automation", "regression testing", "canvas pixel hashing", "solid inlay preview", "FNV-1a hash", "commandrun"]
timestamp: 2026-12-04T17:07:58.702844+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

The browser_exec tool executed a JavaScript/Python regression test comparing revised solid-inlay output on a local test server. It selected the solid grid style, rendered the design image to a canvas, hashed the pixel data with FNV-1a, and verified the preview status returned "Approximate inlay preview" for a 400x786 image with hash 81428837.

## Facts
- Tool: browser_exec, status ok, no error, duration 9251ms
- Session: carlton-stage-regression, task_id local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
- Navigated to http://127.0.0.1:18753/index.html and selected solid grid-style input
- Rendered .design image to canvas (400x786), computed FNV-1a pixel hash 81428837
- Result: mode solid, status Approximate inlay preview
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- regression testing
- canvas pixel hashing
- solid inlay preview
- FNV-1a hash

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
