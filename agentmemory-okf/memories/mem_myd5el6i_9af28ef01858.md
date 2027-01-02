---
type: Fact
title: Adjusting Rapid Change ATC Cups — Abacus ChatLLM session, 2026-04-26
source: aba
description: Adjusting Rapid Change ATC Cups — Abacus ChatLLM session, 2026-04-26
source: abacus | session: abacus:156c6ba73d | date: 2026-04-26 | messages: 14
deployment: ChatLLM Super Agent Deployment (9b6a28428
resource: agentmemory://memory/mem_myd5el6i_9af28ef01858
tags: ["abacus", "conversation", "chatllm", "abacus-session:156c6ba73d", "abacus-deployment:9b6a28428", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:29:04.059Z
source: agentmemory
strength: 7
---
# Content

Adjusting Rapid Change ATC Cups — Abacus ChatLLM session, 2026-04-26
source: abacus | session: abacus:156c6ba73d | date: 2026-04-26 | messages: 14
deployment: ChatLLM Super Agent Deployment (9b6a28428) | abacus_project: chatllm-teams | type: SUPER_AGENT
models: unknown
raw: ~/data/abacus-export/raw/156c6ba73d.json | transcript: /home/davec/data/abacus-export/normalized/markdown/156c6ba73d.md
record-sha256: cb015e68 7ac8f607 01f54081 867b15bd a40c6413 2b8d9336 7522cf3f 8555479f | content-sha256: 1655c5de 378bd9f4 4cbbcf06 f0c792ab 57777a74 859d1d13 513cebce 499579ad
USER [2026-04-26 18:58:55]: I am not understanding how the cups need to be adjusted on the rapid change ATC tool changer

ASSISTANT [2026-04-26 19:00:58]: I'll help you figure out the cup adjustments for the rapid change ATC tool changer!

I'll help you understand how to adjust the cups on a rapid change ATC tool changer. Let me search for technical information and resources on this topic.

[web search: rapid change ATC tool changer cup adjustment]

[web search: ATC tool changer cups alignment]

[web search: automatic tool changer cup adjustment procedure]

[web search: rapid change tool holder cups setup]

Based on my research, I can help you understand the cup adjustment for RapidChange ATC tool changers. Let me create a detailed guide explaining the key adjustment points.

[artifact: rapidchange_atc_cup_adjustment_guide.md]

```markdown
# RapidChange ATC Tool Changer - Cup/Socket Adjustment Guide

## Overview
The "cups" on a RapidChange ATC system refer to the **tool holder sockets/pockets** in the magazine where your collet nuts and tools sit. Proper adjustment is critical for reliable automatic tool changes.

---

## Key Components

### 1. **Sockets (Cups)**
- Made from 3D-printed ABS material for durability and shock absorption
- Hold the collet nut when tool is not in use
- Must be precisely aligned with spindle centerline

### 2. **Center Puck**
- Inserted into the swing arm during alignment
- Used to establish the rotational center point

### 3. **Magazine**
- Holds multiple tool pockets/cups
- Must be aligned to the machine axes first

---

## Critical Adjustment Parameters

### **Alignment Tolerance**
⚠️ **CRITICAL**: Misalignment exceeding **0.2mm (0.008 inches)** will cause threading failures!

If your cups are misaligned by more than this amount, the collet nut may:
- Not thread completely
- Cross-thread (u
```

[artifact: UI File Preview Created]

I've created a comprehensive guide explaining cup adjustment for your RapidChange ATC tool changer. Here are the **key points** you need to understand:

## What Are the "Cups"?
The cups are the **tool holder sockets/pockets** in the magazine where your collet nuts and tools sit when not in the spindle. They're made from 3D-printed ABS material.

## The Most Critical Adjustment: Z-Engage Height

This is what most people struggle with:

1. **Lower the spindle** with a collet nut and tool into the cup
2. Find where the nut sits **freely** in the pocket (no forcing)
3. **Go down an additional 0.5mm** from that point
4. **Save this as your Z-Engage Height** in your controller

## Critical Tolerance
⚠️ **Alignment must be within 0.2mm (0.008")** - anything more will cause the collet nut to fail threading or not engage properly.

## Quick Troubleshooting

**If tools won't load/unload:**
- Check your Z-engage height (most common issue)
- Verify spindle RPM is ~1500 for loading, ~1600 for unloading
- Ensure magazine is level and aligned

**If collet nut gets stuck:**
- Z-engage might be too deep - raise it 0.1-0.2mm
- Check if cup is worn or damaged

The full guide I created includes detailed procedures, controller settings, and visual references. Would you like me to:
1. Create a video tutorial search for your specific machine type?
2. Explain any particular adjustment step in more detail?
3. Help you troubleshoot a specific problem you're experiencing?

[artifact: rapidchange_atc_cup_adjustment_guide.md]

```markdown

```

[artifact: markdown Preview Created]

USER [2026-04-26 19:21:34]: Find where the nut sits freely in the pocket (no forcing) What do you mean?

ASSISTANT [2026-04-26 19:21:48]: Good question - let me clarify that more practically:

## "Sitting Freely" Explanation

When you **lower the spindle with the collet nut down toward the cup**:

1. **Starting position**: Spindle is high, nut is far above the cup
2. **Lower gradually**: Nut gets closer and eventually makes contact with the cup pocket
3. **Continue lowering**: The nut now rests IN the cup, supported by the cup walls
4. **The "free sitting" point**: This is where:
   - The nut is resting in the pocket
   - The cup is supporting the nut's weight
   - **You feel NO additional downward resistance or pressure** from the spindle
   - The nut is not being pushed down by the spindle - gravity is just holding it there

Think of it like **setting a glass on a table**:
- The glass sits on the table (the cup) with its weight
- The table (cup) is supporting it
- Your hand (spindle) is just touching the top, not pushing down
- That's "freely sitting"

## How to Find It

**Practical steps:**

1. **Lower the spindle slowly** by hand or with jog controls (no power)
2. **Watch for contact** - when the nut touches the cup pocket bottom
3. **Keep lowering gently** until you feel the nut is fully resting in the pocket
4. **Stop when resistance increases** - if you try to go lower and feel resistance/pressure, you've gone past the free-sitting point
5. **Back up slightly** - return to the point where it rests comfortably with no force
6. **Mark this Z position** - this is your reference point
7. **Go 0.5mm deeper** - lower 0.5mm more from there
8. **That final position** = your Z-Engage Height to save in your controller

**In simple terms**: The nut should sit in the cup like it's resting on a shelf - not being pushed, not being held up - just naturally settling there.

Does that make more sense?

USER [2026-04-26 19:22:32]: I don't understand how I can do that. This Bindle has no feeling. How am I supposed to feel it?

ASSISTANT [2026-04-26 19:23:52]: You're absolutely right! That was impractical advice - you can't "feel" anything through a CNC spindle. Let me give you the **actual practical method**:

[web search: RapidChange ATC Z engage height setup procedure]

[web search: how to set Z height RapidChange ATC collet nut]

[web search: RapidChange ATC installation Z axis setup]

[web search: RapidChange ATC setup video tutorial]

[web search: RapidChange ATC Z height visual method]

Great point! Here's the **actual visual method** you can use:

## Practical Visual Method for Setting Z-Engage Height

### What You're Actually Looking For:

1. **Put a tool with collet nut in your spindle** (manual mode, spindle off)

2. **Jog the spindle down slowly** into the cup/socket in Pocket 1

3. **Watch the collet nut lower into the cup** - you'll see:
   - **First**: The nut enters the top of the cup
   - **Continue lowering**: The nut goes deeper into the cup
   - **Keep watching**: At some point, the nut **bottoms out** or **stops going deeper** - this is when it's resting on the cup walls/bottom

4. **Visual check - "Sitting Freely" means:**
   - Look at the **gap between your spindle nose and the top of the cup**
   - When the nut is "sitting freely," this gap stops changing as you lower the spindle
   - OR the nut is visually resting at the bottom of the cup pocket
   - Basically: **lower until the collet nut is as deep as it will naturally go** in the cup

5. **Mark this Z-position** in your DRO (Digital ReadOut)

6. **Lower an additional 0.5mm** from that position

7. **This new position = Z-Engage Height** - save this value

---

## Even Simpler Method:

**Just lower the spindle until the collet nut is fully nested in the cup, then go down 0.5mm more.**

The "freely sitting" part just means: don't force it, just let it rest naturally in the cup pocket. You'll **see** when it's fully in the pocket - the nut won't go any deeper without forcing.

---

## Alternative Method (More Precise):

Some users do it this way:

1. **Lower spindle with tool until collet nut touches the bottom of the cup**
2. **Look for the point where downward movement stops naturally** (you'll see the Z-value stop changing for small jog movements)
3. **Go down 0.5mm from there**

Does this make more sense now? You're using your **eyes** to see when the nut is nested in the cup, not trying to "feel" anything.

USER [2026-04-26 19:25:16]: No it still does not make sense because the cup is spring-loaded. Am I supposed to compress this spring fully?

ASSISTANT [2026-04-26 19:30:09]: That's a really important detail - the spring-loaded cups change everything about how this works. Let me find the specific information about how those springs factor into the setup.

[web search: RapidChange ATC spring loaded socket cup adjustment]

[web search: RapidChange ATC spring loaded pocket how to set Z height]

[web search: RapidChange ATC socket spring mechanism setup]

[web search: RapidChange ATC spring cup deflect downward during unload how far]

[web search: RapidChange ATC youtube setup Z height spring socket tutorial]

Let me check the actual setup video - that should show exactly how the spring-loaded cups work in practice.

[web search: RapidChange ATC forum spring compress cup Z height users explain]

[web search: site:forum.onefinitycnc.com RapidChange ATC spring cup Z height]

[web search: site:forum.avidcnc.com RapidChange spring socket setup]

Now I have a muc

… [9474 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/156c6ba73d.md] …

→ Sets where collet NUT rests
            → Controls how the nut engages with the spindle during tool changes
```

The threaded adjustment sets how deep the collet nut sits in the pocket, which affects whether the spindle can properly engage and thread/unthread the nut during a tool change.

## What It Should Be Set To

Honestly, based on everything I've found, **the Redline setup wizard is supposed to handle this for you** — the "Test Engage Height" step in the wizard accounts for wherever the cup is set. The cup height mainly matters for:
- Making sure the nut isn't sitting too high (spindle can't engage properly)
- Making sure the nut isn't sitting too low (spindle bottoms out)

---

## Best Video to Watch

The most useful video showing the internals and ball bearings is this one:

**"RapidChange ATC testing update #3"** — https://www.youtube.com/watch?v=VDYefe_ToP4

It shows the inner cups removed, the ball bearings, the springs underneath, and how the collet nut sits on the bearings. Starting around **3:28** you get close-up views of the inner cups and springs.

---

That said — I want to be straight with you. I haven't found a definitive source that says "thread the inner cup to X height." Have you tried reaching out to **Don at RapidChange** directly? Multiple users mention he's responsive on their Discord server. He'd know the exact setting for your specific setup with the Redline controller.

Would you like help finding their Discord or other direct support channels?
