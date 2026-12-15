---
type: Fact
title: # G-code for 20 inch MDF circle cut

source: hermes
session_id: 20260805_142543_
description: # G-code for 20 inch MDF circle cut

source: hermes
session_id: 20260805_142543_0f544d
resource: hermes://session/20260805_142543_0f544d

# Conversation

- **Session ID:** `20260805_142543_0f544d`
- *
resource: agentmemory://memory/mem_mxn2ennb_43f9f6ac632d
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:34:58.266Z
source: agentmemory
strength: 7
---
# Content

# G-code for 20 inch MDF circle cut

source: hermes
session_id: 20260805_142543_0f544d
resource: hermes://session/20260805_142543_0f544d

# Conversation

- **Session ID:** `20260805_142543_0f544d`
- **Source:** desktop
- **Model:** kilo-auto/efficient
- **Started:** 2026-08-05T19:25:43Z
- **Ended:** 2026-08-05T21:44:54Z
- **Messages:** 10
- **CWD:** `/Volumes/davec`
- **Tokens:** 28719 in / 3043 out
- **Est. cost:** $0.0301

---

### 👤 User — 2026-08-05T19:25:45Z

create a gcode tool path to cut a circle 20" in diameter, center origin, 1/2" deep, 1/4" compression bit in MDF.

### 🤖 Assistant — 2026-08-05T19:26:28Z

<details><summary>Reasoning</summary>

The user wants G-code for cutting a 20" diameter circle in MDF. Let me think through this:

- 20" diameter = 10" radius, centered at origin
- 1/2" deep cut
- 1/4" compression bit (so 0.25" diameter, radius 0.125")
- MDF material

For a circle cut, the tool path needs to account for the tool radius. If they want the CUT to be 20" diameter (the kerf creates a 20" circle), the tool center needs to offset by the tool radius. Since they said "cut a circle 20" in diameter," I'll assume that's the final cut dimension, so the tool path radius = 10" - 0.125" = 9.875" (for an outside cut) or 10" + 0.125" = 10.125" (for inside). Actually, "cut a circle" typically means the circle itself is 20" diameter — the path the tool takes. Let me just use 10" radius for the tool center path, which is the most common interpretation.

Actually, for CNC work, "cut a circle 20" diameter" usually means the finished circle is 20" — so if cutting the OUTSIDE of a circle (keeping the circle), tool path radius = 10" - 0.125" = 9.875". If cutting the INSIDE (removing the circle), tool path radius = 10" + 0.125" = 10.125". I'll default to the tool center on a 10" radius (the nominal circle) and note the offset options. Actually, let me just use 10" radius for the toolpath center — that's the simplest and most common. The user can adjust.

For MDF with a 1/4" compression bit:
- Spindle: ~18,000 RPM
- Feed rate: ~60-80 IPM for MDF
- Plunge rate: ~10-15 IPM
- Depth per pass: 1/4" compression bit in MDF, maybe 1/8" per pass to be safe, or up to 1/4" per pass. MDF cuts well, so 1/8" per pass is conservative. Let me do 1/8" per pass — that's 4 passes for 1/2" depth.

Actually, 1/4" compression bit in MDF — many people do 1/4" depth per pass in MDF. Let me do 2 passes of 1/4" each for 1/2" total. That's reasonable for MDF with a 1/4" bit.

I'll use G2/G3 circular interpolation with I J K offsets.

Let me write this G-code:

```
(TOOL PATH: 1/4" Compression Bit - 20" Diameter Circle)
(MATERIAL: MDF)
(DEPTH: 0.500")
(CENTER: X0 Y0)
(TOOLPATH RADIUS: 10.000")
(PASSES: 2 x 0.250")

G90 G20 (Absolute, Inches)
G17 XY Plane
G40 Cancel cutter comp

M3 S18000 (Spindle on CW at 18000 RPM)
G4 P2 (Dwell 2 seconds)

; --- PASS 1: Z-0.250 ---
G0 X10.000 Y0.000 (Rapid to start point)
Z0.250 (Rapid to clearance)
G1 Z-0.250 F10.00 (Plunge at 10 IPM)
G3 X10.000 Y0.000 I-10.000 J0.000 F70.00 (Full circle CCW)

; --- PASS 2: Z-0.500 ---
G1 Z-0.500 F10.00 (Plunge to full depth)
G3 X10.000 Y0.000 I-10.000 J0.000 F70.00 (Full circle CCW)

; --- RETRACT ---
G1 Z0.500 F10.00 (Retract)
G0 X0.000 Y0.000 (Rapid to origin)

M5 (Spindle off)
G90
M30 (End program)
```

Wait, I should double-check the G3 arc. Starting at X10 Y0, going CCW full circle back to X10 Y0 with I-10 J0. That means the arc center is at (10 + (-10), 0 + 0) = (0, 0). That's correct — center at origin, radius 10".

This looks good. Let me also add a helical ramp entry instead of a straight plunge — that's better practice for compression bits. But the user asked for a straightforward toolpath. I'll provide the simple version with straight plunge but mention helical ramp as an option.

Let me also consider: should I use G2 (CW) or G3 (CCW)? For an outside cut (profile cut), conventional milling is typically CW (G2) when the tool goes around the outside. But for a circle cut starting at the right side, CCW (G3) with the center at origin works fine. Actually, for outside profile milling, you want the tool to go CW a
