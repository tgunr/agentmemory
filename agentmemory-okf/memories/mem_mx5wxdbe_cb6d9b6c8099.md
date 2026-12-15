---
type: Fact
title: # Printing CMYK lithophane on Prusa XL

source: hermes
session_id: local-a09eaa4
description: # Printing CMYK lithophane on Prusa XL

source: hermes
session_id: local-a09eaa4d92538f5eae61728aa4b6a2323e7b87887921cfc31232cb7bc66a2bd1
resource: hermes://session/local-a09eaa4d92538f5eae61728aa4b6a
resource: agentmemory://memory/mem_mx5wxdbe_cb6d9b6c8099
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software"]
timestamp: 2026-12-02T09:17:42.174Z
source: agentmemory
strength: 7
---
# Content

# Printing CMYK lithophane on Prusa XL

source: hermes
session_id: local-a09eaa4d92538f5eae61728aa4b6a2323e7b87887921cfc31232cb7bc66a2bd1
resource: hermes://session/local-a09eaa4d92538f5eae61728aa4b6a2323e7b87887921cfc31232cb7bc66a2bd1

# Conversation

- **Session ID:** `local-a09eaa4d92538f5eae61728aa4b6a2323e7b87887921cfc31232cb7bc66a2bd1`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-11-30T18:05:56Z
- **Ended:** 2026-12-01T13:55:45Z
- **Messages:** 15
- **CWD:** `/Volumes/projects/Software`
- **Tokens:** 37438 in / 7824 out

---

### 👤 User — 2026-11-30T18:05:57Z

How do I make a CYMK lithophane on a prusa XL printer?

### 🤖 Assistant — 2026-11-30T18:06:31Z

<details><summary>Reasoning</summary>

The user is asking how to make a CMYK lithophane on a Prusa XL printer. This is a technical question about 3D printing, specifically:

1. CMYK lithophane - multi-material 4-color printing (Cyan, Magenta, Yellow, Key/Black) for lithophane images
2. Prusa XL - Prusa Research's large CoreXY printer with up to 5 tool heads / MMU capability? Actually the Prusa XL has up to 5 print heads (tool changer), not MMU. It can print with multiple materials/colors via multiple tool heads.

Wait, Prusa XL: It's a large format printer with up to 5 independent print heads (tool changers). It supports multi-material/multi-color printing via multiple nozzles. It does NOT use MMU (that's the MK4/Mini with MMU3). The XL uses tool changers.

For a CMYK lithophane, you'd need 4 colors/materials: Cyan, Magenta, Yellow, Black filaments, plus possibly white. A lithophane is typically printed in white/translucent material where thickness varies to create the image. A CMYK lithophane would use colored filaments to create a color image when backlit.

Key considerations:
- Prusa XL has up to 5 tool heads, so 4 colors + white is feasible
- Need to separate image into CMYK channels
- Need to generate 4 lithophane STLs (one per channel) or use multi-material slicing
- PrusaSlicer supports multi-material printing
- Color management, filament profiles, purge/wipe towers, ooze shields
- Layer height, nozzle size, translucency
- Prusa XL specifics: large build volume (36x36x36 cm), input shaping, pressure advance, etc.

This is a knowledge question - I don't necessarily need to run tools unless I want to verify specific specs. Let me think about what's accurate:

Prusa XL:
- Build volume: 36 × 36 × 36 cm (single head), less with multiple heads due to head parking
- Up to 5 tool heads
- All-metal hotend, Nextruder
- PrusaSlicer is the slicer
- Multi-material via tool change, not MMU
- Nozzle: 0.25mm, 0.4mm, 0.6mm options? Standard 0.4mm

CMYK lithophane workflow:
1. Take source image
2. Convert to CMYK (Photoshop, GIMP, online tools, ImageMagick)
3. Generate lithophane from each channel (thickness = ink coverage? Actually for CMYK lithophane backlit, you print layers of cyan, magenta, yellow, black where thickness controls how much light passes through each color)
4. Actually there are different approaches:
   - "Color lithophane" where each color channel is a separate lithophane layer, printed in corresponding colored filament, stacked
   - Multi-material single object where each channel is extruded in its color
5. Slice in PrusaSlicer with multi-material settings (4 extruders = C, M, Y, K)
6. Print on Prusa XL with 4 tool heads loaded with C/M/Y/K filament

Tools mentioned in the community:
- ItsLitho (web-based lithophane generator) - supports multi-color? ItsLitho is a popular lithophane generator
- Image to Lithophane converters
- PrusaSlicer for multi-material
- "Multi-color lithophane" - there are specific workflows

Actually, for a true CMYK lithophane on Prusa XL, the approach would be:
- Use a tool like ItsLitho or similar to generate a multi-material/stl
- Or generate 4 heightmaps (C, M, Y, K) and create 4 STLs
- Import all 4 into PrusaSlicer, assign each to a different extruder/color
- Enable "Print as single object" with multi-material
- Configure purge tower / wipe tower between tool changes
- Print

Key Prusa XL considerations:
- Tool change takes time; each color change requires purge
- Large purge tower wastes material but necessary
- XL's 5 heads mean no tool cha
