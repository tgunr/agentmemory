---
type: CommandRun
title: Mobile Layout Audit via Browser Execution
description: Testing responsiveness and overflow issues on carltoncrafted.com
resource: agentmemory://observation/obs_mxosxo1j_3058e2af3a74
tags: ["mobile emulation", "viewport dimensions", "DOM overflow detection", "CDP Emulation.setDeviceMetricsOverride", "commandrun"]
timestamp: 2026-12-15T14:33:35.479868+00:00
source: agentmemory
session_id: local-7350fd1bc93ff9856d8553a6c895bcf6b4015adaa64d734c627bccf96965f47d
importance: 4
confidence: 1
---
# Summary

The agent executed a browser script to audit several pages on carltoncrafted.com for mobile layout issues. While no overflow culprits were found, the reported innerWidth of 1800 across all pages suggests a potential discrepancy in how the viewport emulation is interacting with the site's layout.

## Facts
- Target URLs: /, /pages/contact.php, /signs/signs.html, /designs/
- Mobile emulation used: 390x844 (iPhone-like dimensions) with scale factor 3
- All tested URLs reported inner width of 1800 despite mobile emulation, suggesting emulation might not be overriding the viewport correctly or the page is forcing a desktop width.
- No horizontal overflow detected (overflow: False) across tested pages.

## Concepts
- mobile emulation
- viewport dimensions
- DOM overflow detection
- CDP Emulation.setDeviceMetricsOverride

## Files
- `https://carltoncrafted.com/`
- `https://carltoncrafted.com/pages/contact.php`
- `https://carltoncrafted.com/signs/signs.html`
- `https://carltoncrafted.com/designs/`

_Importance: 4 · Confidence: 1_
