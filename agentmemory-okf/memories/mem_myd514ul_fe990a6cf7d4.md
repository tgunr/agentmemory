---
type: Fact
title: CNC and Laser Origin Alignment — Abacus ChatLLM session, 2026-01-30
source: abac
description: CNC and Laser Origin Alignment — Abacus ChatLLM session, 2026-01-30
source: abacus | session: abacus:1b6985f9 | date: 2026-01-30 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd514ul_fe990a6cf7d4
tags: ["abacus", "conversation", "chatllm", "abacus-session:1b6985f9", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:18:37.248Z
source: agentmemory
strength: 7
---
# Content

CNC and Laser Origin Alignment — Abacus ChatLLM session, 2026-01-30
source: abacus | session: abacus:1b6985f9 | date: 2026-01-30 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, CLAUDE_V4_5_HAIKU
raw: ~/data/abacus-export/raw/1b6985f9.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1b6985f9.md
record-sha256: 12174403 d133f8c6 bce92e8d 6f9f4217 828cf0fa d31059b1 5d32b2db ecdddd25 | content-sha256: 742e5f45 510e9305 9ad79a2b 00b5c37e c75a3efb e78fe8b4 60803a8c 8da4e915
USER [2026-01-30 15:06:48]: I have a hybrid project to perform using both the CNC using a 1/8 inch bit and a laser. The problem arises is finding the exact origin point for both uses. What I have done is created a set of targets in the lower left upper left upper right lower right in center and burnt a hole in the stock material. Those positions are one inch from each edge and in the exact center of the stock according to how I set the laser origin by setting the laser dot to the bottom left edge of the stock I then put in a V bit.set the home to bottom left of stock and used MDI to set X 1 Y 1. The bit is not in center of the burn mark so positioned it over the first hole, which should've been 1 inch in from the left and right from the bottom left instead the center of the bit is at 1.150 X and 1.041 Y so how do I organize or set up the system search that the laser will be exactly in the same place as the bit. When I setup the laser origin I use a Red Crosshair and and position it so it is halfway over bottom left and then use and offset of G0 X0.081 Y-1.528 and then set the X Y as zero.

ASSISTANT [2026-01-30 15:07:00]: I can see you're dealing with a calibration issue between your laser and CNC bit origins. Let me first look at your NGC file to understand your setup better.

Now I understand your issue. You have a **calibration offset** between your laser and CNC bit. Here's the problem and solution:

### Your Current Situation:
- **Laser origin**: Set using red crosshair at bottom-left corner with offset `G0 X0.081 Y-1.528`
- **CNC bit origin**: Set at bottom-left corner (X0 Y0)
- **Discrepancy found**: When you positioned the bit at X1 Y1, it was actually at X1.150 Y1.041

### The Root Cause:
Your laser and CNC bit have **different mechanical offsets** from their respective reference points. The laser's red dot and the CNC bit's tip don't align with the same physical location on your machine.

### Solution - Create a Unified Offset System:

**Step 1: Document Your Calibration Offset**
- Laser offset from bottom-left: X+0.081, Y-1.528
- CNC bit offset from bottom-left: X+0.150, Y+0.041 (based on your measurement)
- **Difference**: X = 0.150 - 0.081 = 0.069", Y = 0.041 - (-1.528) = 1.569"

**Step 2: Choose Your Master Origin**
Use the **CNC bit as your master** since it's more precise for actual cutting. Adjust your laser offset to match:
- New laser offset should be: X0.081 + 0.069 = **X0.150**, Y-1.528 + 1.569 = **Y0.041**

**Step 3: Update Your Laser Setup**
When setting laser origin next time:
1. Position red crosshair at bottom-left
2. Use offset: `G0 X0.150 Y0.041` (instead of your current offset)
3. Set X Y as zero

**Step 4: Verify with Your Target Holes**
Run a test: Move to X1 Y1 with both laser and bit—they should now align perfectly over your burn marks.

### Alternative: Use G54 Work Offset
If your controller supports it, create separate work offsets:
- **G54**: CNC bit origin (current setup)
- **G55**: Laser origin (with your calibration offset)

Then switch between them in your programs with `G54` or `G55` commands.

This way, you maintain one master coordinate system and switch tools without confusion.
