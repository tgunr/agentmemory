---
type: CommandRun
title: macOS DXF UTI and LaunchServices handler inspection
description: queried QuickLook plugins, defaults domain, and UTI tools for DXF associations
resource: agentmemory://observation/obs_mw6ml4n1_a04734abe747
tags: ["macOS LaunchServices", "Uniform Type Identifier (UTI)", "DXF file association", "QuickLook plugin", "com.atomicgeese.dxf", "com.autodesk.mac.dxf", "commandrun"]
timestamp: 2026-11-07T16:36:19.256809+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

The agent ran a composite shell command to investigate how macOS handles DXF files, checking QuickLook plugins, LaunchServices default handlers, and UTI tooling. The LaunchServices defaults domain revealed two DXF content type registrations (com.atomicgeese.dxf and com.autodesk.mac.dxf), but neither has a default handler role assigned. No matching QuickLook plugins were found and duti is not available, suggesting no default DXF viewer/editor is configured.

## Facts
- Two DXF content types registered in LaunchServices: com.atomicgeese.dxf and com.autodesk.mac.dxf
- Both registrations have LSHandlerRoleAll = "-", indicating no default handler role assigned
- Modification timestamps 812148525 and 811759161 for the respective DXF UTI entries
- qlmanage QuickLook plugin listing returned no matches for dxf/cad/draw patterns
- duti utility is not installed on the system
- mdls query on /dev/null failed with "could not find /dev/null"

## Concepts
- macOS LaunchServices
- Uniform Type Identifier (UTI)
- DXF file association
- QuickLook plugin
- com.atomicgeese.dxf
- com.autodesk.mac.dxf

_Importance: 4 · Confidence: 1_
