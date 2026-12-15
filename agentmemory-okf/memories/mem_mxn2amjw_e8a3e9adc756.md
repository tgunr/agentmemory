---
type: Fact
title: # Accounting For Stock Skew When Probing

source: hermes
session_id: 20260629_14
description: # Accounting For Stock Skew When Probing

source: hermes
session_id: 20260629_142553_9d1cb0
resource: hermes://session/20260629_142553_9d1cb0

# Conversation

- **Session ID:** `20260629_142553_9d1cb0
resource: agentmemory://memory/mem_mxn2amjw_e8a3e9adc756
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:28:43.310Z
source: agentmemory
strength: 7
---
# Content

# Accounting For Stock Skew When Probing

source: hermes
session_id: 20260629_142553_9d1cb0
resource: hermes://session/20260629_142553_9d1cb0

# Conversation

- **Session ID:** `20260629_142553_9d1cb0`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-29T19:25:57Z
- **Ended:** 2026-06-30T17:31:55Z
- **Messages:** 46
- **CWD:** `/Volumes/davec`
- **Tokens:** 132 in / 4425 out
- **Est. cost:** $0.0477

---

### 👤 User — 2026-06-29T19:25:57Z

When using a probe block to set the X, Y, and Z coordinates, how do you account for skew of the stock? The corner may be 0 but the stock could be rotated 20 degrees and it would still be zero.

### 🤖 Assistant — 2026-06-29T19:26:29Z

<details><summary>Reasoning</summary>

The user is asking a great practical CNC question about workpiece alignment. They're probing a corner to set X0, Y0, Z0, but if the stock is rotated (skewed) on the table, just finding one corner doesn't tell you the actual orientation of the workpiece. The toolpath assumes the part is aligned to machine axes, but if the stock is rotated even a small amount, your cuts will be off — and it gets worse the further you go from the origin.

This is a fundamental setup question. Let me address this with the practical solutions we use on the shop floor.

</details>

Great question — and you're absolutely right to think about this. This is one of those things that bites people, especially on longer parts or tightertolerance work. You touch the corner, set your zeroes, and think you're golden, but if that stock is rotated even 2° off square, by the time your tool is 12" across the part, you're off by nearly half an inch. That's a scrapped piece.

Here's how you actually account for it:

## The Core Problem

A single corner probe tells you **where one point is**, but nothing about **orientation**. You've established a point, not a coordinate system. You need **two references** to lock down both position *and* rotation.

## Solutions (from simplest to most robust)

### 1. Two-Edge Probe (Most Common Shop Method)

After touching off your X0/Y0 corner:
- Move along one edge (say the long Y-edge of your stock)
- Touch off a **second point** along that edge at a known distance
- Calculate the angle: `θ = arcsin(ΔX / distance)` 
- Either **rotate your stock** to bring it square, or **rotate your toolpath** in CAM to match the actual angle

Most probe macros (including the ones on the Redline) can do a two-point edge find and report the angle. If your stock is off by 20° like you said, you're not just tweaking — you're re-clamping.

### 2. Rotate the Stock (Best for Large Misalignment)

If you're 20° off, that's a setup problem, not a compensation problem. Fix it at the vice/clamps:
- Use a **parallel** against your fixed jaw and tap the stock with a mallet until a dial indicator reads zero along the edge
- On the Foreman with its ball screws and rigidity, even a light tap with a dead-blow mallet will shift stock reliably
- Re-tighten and re-probe

### 3. Rotate the Toolpath in CAM (For Small Misalignment)

If it's just 0.5°–1° off (which happens with rough-sawn stock):
- Most CAM software (Fusion 360, VCarve, Aspire) lets you rotate your toolpath by a specific angle
- Probe two points, get the angle, rotate the toolpath to match
- This is common in sign making and woodworking where stock isn't perfectly milled

### 4. Fixture-Based Alignment (Production / Repeat Work)

If you're running multiples:
- Build a **fixture with pinned stops** — two dowel pins in your spoil board that the stock registers against
- Every piece goes in the same spot, same orientation, no re-probing needed
- The pins establish both position and rotation simultaneously

### 5. Full 3-Point or 4-Point Probing

Some probe routines touch:
- **X-min edge** (two points → establishes Y-axis angle)
- **Y-min edge** (two points → establishes X-axis angle)  
- **Z surface** (one or multiple points for flatness)

This gives you the complete transformation — angle, position, and even reveals if the stock surface isn't flat (which matters for Z depth consistency).

## The Math (Quick & Dirty)

If
