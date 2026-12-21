---
type: CommandRun
title: Browser regression test for solid inlay preview mode
description: carlton-prod-regression session on carltoncrafted.com
resource: agentmemory://observation/obs_mx98lmli_ccccc4ff2c77
tags: ["browser automation", "CDP (Chrome DevTools Protocol)", "canvas fingerprinting", "regression testing", "ブラウザ自動化", "commandrun"]
timestamp: 2026-12-04T17:07:48.774630+00:00
source: agentmemory
session_id: local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce
importance: 5
confidence: 1
---
# Summary

Executed a browser automation script in the carlton-prod-regression session to verify the solid inlay preview mode on carltoncrafted.com. The script switched the preview mode, rendered a design image to canvas, and hashed the pixel data to produce a deterministic fingerprint (hash 81428837, dimensions 400x786). The preview status confirmed 'Approximate inlay preview', indicating the regression check completed successfully.

## Facts
- Tool: browser_exec, duration 9367ms, status ok, no error
- Navigated to https://carltoncrafted.com/designs/?cat=Floral and set #previewMode to 'solid' via CDP
- Captured canvas image data (400x786), computed FNV-1a hash: 81428837
- Preview status reported: 'Approximate inlay preview'
- Workspace: /Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce

## Concepts
- browser automation
- CDP (Chrome DevTools Protocol)
- canvas fingerprinting
- regression testing
- ブラウザ自動化

## Files
- `/Users/davec/.hermes/cache/browser-use/workspace/local-ba502811945e5830acf9de24d21c2a936d71c55340063d110d975f988cf095ce`

_Importance: 5 · Confidence: 1_
