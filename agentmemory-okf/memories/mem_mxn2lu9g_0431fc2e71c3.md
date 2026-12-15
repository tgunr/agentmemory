---
type: Fact
title: # CNC Tool Radius Offset Calculation Error

source: hermes
session_id: 20260629_
description: # CNC Tool Radius Offset Calculation Error

source: hermes
session_id: 20260629_160804_a5ef0a
resource: hermes://session/20260629_160804_a5ef0a

# Conversation

- **Session ID:** `20260629_160804_a5ef
resource: agentmemory://memory/mem_mxn2lu9g_0431fc2e71c3
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:46.028Z
source: agentmemory
strength: 7
---
# Content

# CNC Tool Radius Offset Calculation Error

source: hermes
session_id: 20260629_160804_a5ef0a
resource: hermes://session/20260629_160804_a5ef0a

# Conversation

- **Session ID:** `20260629_160804_a5ef0a`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-29T21:08:07Z
- **Ended:** 2026-06-30T17:31:55Z
- **Messages:** 11
- **CWD:** `/Volumes/davec`
- **Tokens:** 30 in / 45256 out
- **Est. cost:** $0.1251

---

### 👤 User — 2026-06-29T21:22:53Z

I have a piece of maple stock on the CNC machine that is 16 inches wide and 19 and three quarters inches high.I set the origin to the lower left of the stock. I then offset the origin by -1.25 on both the X and Y.To account for the bit diameter of one quarter inchas I want to be able to run a cutting tool path along me outside of the current stock.The left-hand side looks OK. It is cutting right next to the edge of the left side.But then it issues a G-code 16, which is going to be cutting into the stock.Instead of along outside right edge. What am I doing wrong here?

### 🤖 Assistant — 2026-06-29T21:22:53Z

<details><summary>Reasoning</summary>

Let me analyze this problem carefully.

The user has:
- Maple stock: 16" wide (X) × 19.75" high (Y)
- Origin set at lower-left of stock
- Offset origin by -1.25" on both X and Y (to account for 1/4" bit diameter)
- Using a 1/4" diameter end mill (radius = 0.125")
- Wants to cut along the outside of the stock

The issue: Left side cuts correctly, but then a G16 command causes the tool to cut INTO the stock instead of along the right edge.

Wait, G16? In standard G-code, G16 is Polar Coordinate Interpolation. 

But I'm wondering if the user is actually seeing "G16" or if they mean a different command—maybe they're referring to the actual cut distance, or perhaps there's a confusion about which G-code is being called when the tool path deviates from the right edge.

The real issue seems to be the origin offset calculation. The user offset by -1.25", but a 1/4" diameter bit only needs a 0.125" radius offset for outside profile cutting. That 1.25" offset is ten times larger than needed, which would push the tool way too far from the intended cutting edges.

But there's likely a work coordinate offset (G54) also in play here—the origin was set at the lower-left of the stock initially, then shifted by -1.25" on both axes, creating this cumulative offset problem. I'm working through the tool positioning at each corner of the stock. The left side checks out—the tool's cutting edge aligns perfectly with the stock edge. But on the right side, the tool center at 16.5 would place the right cutting edge at 16.625, which is actually past the stock boundary at 16. Let me recalculate this geometry to make sure I'm getting the offset right. Right, so with the work coordinate system origin at (-1.25, -1.25), the tool moves to position X16.5 Y20.5, placing the tool center at (15.25, 18.25) in WCS. Now I'm checking if the 1/4" diameter bit actually clips the right edge of the stock at X=16 by testing whether the circle equation is satisfied at that boundary point.

After working through the math, the bit doesn't actually reach the right edge—it stays entirely within the stock at X=15.375 max. This suggests the problem might be something different than I initially thought. Maybe G16 is being interpreted as polar coordinate mode rather than a literal tool position, which would change how the coordinates are actually being interpreted. Let me reconsider this scenario more carefully. I'm wondering if the user is actually seeing G1, G2, or G3 commands, or if G16 (the polar coordinate command) is somehow active in the program. But stepping back, the core issue is that the tool is cutting into the stock instead of along the edge, and I need to focus on why the offset calculation would produce that result rather than getting caught up in what command codes might be involved.

Wait—I think I've got it. The user probably set the WCS origin 1.25" from the stock's lower-left corner, thinking they needed to account for the bit radius, but 1.25" is ten times larger than the 1/4" bit radius of 0.125". T
