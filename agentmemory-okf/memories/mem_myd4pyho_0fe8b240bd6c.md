---
type: Fact
title: Change Default Extruder PrusaSlicer — Abacus ChatLLM session, 2025-09-27
source:
description: Change Default Extruder PrusaSlicer — Abacus ChatLLM session, 2025-09-27
source: abacus | session: abacus:611576cc6 | date: 2025-09-27 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus
resource: agentmemory://memory/mem_myd4pyho_0fe8b240bd6c
tags: ["abacus", "conversation", "chatllm", "abacus-session:611576cc6", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:09:56.778Z
source: agentmemory
strength: 7
---
# Content

Change Default Extruder PrusaSlicer — Abacus ChatLLM session, 2025-09-27
source: abacus | session: abacus:611576cc6 | date: 2025-09-27 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, GEMINI_2_5_FLASH, OPENAI_GPT5_LOW
raw: ~/data/abacus-export/raw/611576cc6.json | transcript: /home/davec/data/abacus-export/normalized/markdown/611576cc6.md
record-sha256: 37c14213 55201ff3 d8d0d2fd b58db486 2a98d3f9 238141c8 db7ba019 408008cb | content-sha256: f47ac034 2282e631 944a0f8a 3fae0ae8 0f179bbd 82abbf0e eb5f6091 d975f6b5
USER [2025-09-27 16:22:51]: Using PrusaSlicer, how do I change the default extruder
?

ASSISTANT [2025-09-27 16:22:55]: I can't directly help you with PrusaSlicer as I don't have access to external applications. However, I can tell you that in most slicers, including PrusaSlicer, you can usually change the default extruder in the printer settings or configuration section. Look for something like "Printer Settings," "Extruders," or "Toolhead" in the software's menus. You should be able to select which extruder is the default there.

USER [2025-09-27 16:24:47]: Search the web for answer

ASSISTANT [2025-09-27 16:25:15]: ### Change the “default” extruder in PrusaSlicer

PrusaSlicer’s “Default” extruder for objects comes from the Multiple Extruders settings in your Print Settings preset. To make a different tool the default:

1) Open Print Settings → Multiple Extruders  
2) Set the tools you want for:
   - Perimeters
   - Infill
   - Solid infill
   - Skirt/Brim
   - Support material and interface
   - (and any other listed features)
3) Save this as a new Print Settings preset.  
4) On the Plater, leave models’ Extruder set to “Default.” They will now use the tool numbers you set above.

References:
- Official guide to assigning tools/colors/extruders: Print Settings → Multiple Extruders [Prusa Knowledge Base](https://help.prusa3d.com/article/assigning-tools-colors-extruders_124811)  
- Community confirmation that “Default” pulls from the Multiple Extruders page (not hardcoded to extruder 1) [PrusaSlicer Forum](https://forum.prusa3d.com/forum/prusaslicer/how-to-assign-default-extruder/)

Optional (force the initial tool at print start):
- Add a tool select (e.g., T3) in Printer Settings → Custom G-code → Start G-code to ensure the printer starts on your chosen tool. Example approach discussed here: [Reddit](https://www.reddit.com/r/prusa3d/comments/1b7un7c/prusaslicer_has_a_way_to_set_initial_extruder/)
