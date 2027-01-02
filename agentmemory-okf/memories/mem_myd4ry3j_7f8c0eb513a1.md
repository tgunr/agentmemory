---
type: Fact
title: Fix Inverted Camera Overlay — Abacus ChatLLM session, 2025-10-11
source: abacus 
description: Fix Inverted Camera Overlay — Abacus ChatLLM session, 2025-10-11
source: abacus | session: abacus:b72ed76ce | date: 2025-10-11 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project
resource: agentmemory://memory/mem_myd4ry3j_7f8c0eb513a1
tags: ["abacus", "conversation", "chatllm", "abacus-session:b72ed76ce", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:11:29.267Z
source: agentmemory
strength: 7
---
# Content

Fix Inverted Camera Overlay — Abacus ChatLLM session, 2025-10-11
source: abacus | session: abacus:b72ed76ce | date: 2025-10-11 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_MINIMAL
raw: ~/data/abacus-export/raw/b72ed76ce.json | transcript: /home/davec/data/abacus-export/normalized/markdown/b72ed76ce.md
record-sha256: 38a80027 08cbfe8f ad9170c9 66f6f362 c23bf558 ee53192b 81499fb3 dca0acb1 | content-sha256: 59d302ed 46fe3f0b 70bbd3f4 344a457f dd70b158 4ef064b6 ebce1046 0b052bb0
USER [2025-10-11 21:31:13]: In Lightburn, my camera overlay is inverted. How do I correct that?

ASSISTANT [2025-10-11 21:31:23]: Here are the quickest ways to fix an inverted LightBurn camera overlay:

1) Use the built‑in Flip controls
- Open LightBurn and go to Window > Camera Control to show the Camera panel.
- In the Camera panel, look for the “Flip Horizontally” and “Flip Vertically” toggles.
- Toggle the one that corrects your specific inversion:
  - Mirror image left/right? Turn on Flip Horizontally.
  - Upside‑down image? Turn on Flip Vertically.
  - Both wrong? Enable both.

2) Re-run camera alignment if needed
- If the overlay still doesn’t line up after flipping, redo the alignment/calibration:
  - Tools > Calibrate Camera Lens (only if you changed lens/camera or never did this).
  - Tools > Calibrate Camera Alignment to re-map the bed to the camera view.
- Follow the prompts and use the printed target. Make sure your material is flat and lighting is even.

3) Check the physical camera orientation
- Ensure the camera is mounted in the intended orientation (not rotated 180°).
- If you rotate the camera physically, revisit the flip toggles and alignment to match.

4) Windows/Mac camera settings (rare)
- If you’re using a virtual camera driver or system-level camera app that’s applying a mirror, disable mirroring there. LightBurn’s flip settings should normally handle this, though.

Tips:
- Do flips first, then alignment. Changing flips after calibration invalidates the mapping.
- Save your alignment once it’s correct so you don’t have to redo it.
