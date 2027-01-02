---
type: Fact
title: Snapmaker 2 Home Settings — Abacus ChatLLM session, 2025-10-07
source: abacus | 
description: Snapmaker 2 Home Settings — Abacus ChatLLM session, 2025-10-07
source: abacus | session: abacus:50e9d9b48 | date: 2025-10-07 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: 
resource: agentmemory://memory/mem_myd4r9kq_756abbbc0878
tags: ["abacus", "conversation", "chatllm", "abacus-session:50e9d9b48", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:10:57.858Z
source: agentmemory
strength: 7
---
# Content

Snapmaker 2 Home Settings — Abacus ChatLLM session, 2025-10-07
source: abacus | session: abacus:50e9d9b48 | date: 2025-10-07 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_LOW
raw: ~/data/abacus-export/raw/50e9d9b48.json | transcript: /home/davec/data/abacus-export/normalized/markdown/50e9d9b48.md
record-sha256: f4981e98 0d8b1a20 b458c040 570a0178 a810de8a 6061b4a5 a2405b38 a2021296 | content-sha256: 14d70251 7d5a2608 34766b0d bff295a2 b11bd878 d4fc6ed3 3c8ead12 b4e63e46
USER [2025-10-07 16:57:07]: ON SNAPMAKER 2 HOW TO FIND THE CURRENT HOME SETTINGS?

ASSISTANT [2025-10-07 16:57:47]: ### How to view current “home” (origin) offsets on Snapmaker 2.0

Use the printer’s G-code console (via Snapmaker Luban or any serial terminal) and run:

- M503 — prints a report of current settings, including home offsets
- Optional checks:
  - M206 with no args won’t print, but the M503 output includes the M206 X/Y/Z home offsets
  - M851 — shows probe/nozzle Z offset (related to Z home)
  - M1007 — Snapmaker-specific: reports homed state, active coordinate system, and origin offset

Typical flow:
1) Connect Luban to the machine (USB/Wi‑Fi), open the Console/Terminal.
2) Send:
   - M503  (look for lines showing “M206 X… Y… Z…” and other offsets)  
   - M851  (to see the probe Z offset)  
   - M1007 (to see origin/coordinate info on Snapmaker)
3) If you later change offsets (M206/M851), use M500 to save to memory.

References:
- Snapmaker G-code: M206 Set Home Offsets (view with M503) [Snapmaker Docs](https://snapmaker.github.io/Documentation/gcode/M206)
- M503 Report Settings [Snapmaker Docs](https://snapmaker.github.io/Documentation/gcode/M503)
- Snapmaker 2.0 G-code commands overview (Marlin-based) [Snapmaker Wiki](https://wiki.snapmaker.com/en/Snapmaker_Luban/manual/2_supported_gcode_references)
