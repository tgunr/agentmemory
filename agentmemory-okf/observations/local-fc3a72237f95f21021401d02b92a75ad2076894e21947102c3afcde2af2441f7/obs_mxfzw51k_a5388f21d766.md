---
type: WebFetch
title: Researching 3Dconnexion Macro and Keyboard Mapping
description: Scraping forum threads regarding keyboard macros and XML profiles
resource: agentmemory://observation/obs_mxfzw51k_a5388f21d766
tags: ["keyboard macro", "XML profile mapping", "3Dconnexion 3DxWare", "axis direction mapping", "webfetch"]
timestamp: 2026-12-09T10:38:25.928986+00:00
source: agentmemory
session_id: local-fc3a72237f95f21021401d02b92a75ad2076894e21947102c3afcde2af2441f7
importance: 5
confidence: 1
---
# Summary

The agent scraped 3Dconnexion forum threads to understand how to implement keyboard macros and custom axis mappings. The findings confirm that while basic clicks/arrows are in the GUI, more complex mappings (like WASD) require editing XML profile files.

## Facts
- Mouse clicks and arrow keys are pre-defined in 3Dconnexion Properties - Buttons under categories 2DMouse and Keyboard.
- Mapping keyboard buttons to axis directions can be achieved by modifying XML profiles.
- Default profiles are located in C:\Program Files\3Dconnexion\3DxWare\3DxWinCore64\Cfg.
- Custom profiles (changes made via GUI) are saved in the user's APPDATA path.

## Concepts
- keyboard macro
- XML profile mapping
- 3Dconnexion 3DxWare
- axis direction mapping

## Files
- `C:\Program Files\3Dconnexion\3DxWare\3DxWinCore64\Cfg`

_Importance: 5 · Confidence: 1_
