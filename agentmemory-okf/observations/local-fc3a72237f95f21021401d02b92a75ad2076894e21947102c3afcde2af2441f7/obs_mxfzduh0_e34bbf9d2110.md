---
type: Search
title: 3Dconnexion Radial Menu Configuration
description: Researching how to assign radial menus via XML settings
resource: agentmemory://observation/obs_mxfzduh0_e34bbf9d2110
tags: ["XML configuration", "3Dconnexion 3DxWare", "Radial Menu", "Global configuration", "button mapping", "search"]
timestamp: 2026-12-09T10:24:12.420490+00:00
source: agentmemory
session_id: local-fc3a72237f95f21021401d02b92a75ad2076894e21947102c3afcde2af2441f7
importance: 5
confidence: 1
---
# Summary

The user searched for how to assign a radial menu to a button in 3Dconnexion 3DxWare. The search results indicate that while there may be no GUI support for certain global configurations, it can be achieved manually by editing XML configuration files in the appdata directory.

## Facts
- Radial menu settings can be applied globally by editing XML files in %appdata%/3Dconnexion/3DxWare/Cfg.
- Manual configuration requires moving XML entries from application-specific files to Global.xml.
- Button actions are defined within a <ButtonActions> section in the XML.
- A typical ButtonAction entry uses <ButtonAction Type="Menu"> with a specific ID and MenuID.

## Concepts
- XML configuration
- 3Dconnexion 3DxWare
- Radial Menu
- Global configuration
- button mapping

## Files
- `%appdata%/3Dconnexion/3DxWare/Cfg/Global.xml`

_Importance: 5 · Confidence: 1_
