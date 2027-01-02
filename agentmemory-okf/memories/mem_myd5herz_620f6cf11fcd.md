---
type: Fact
title: Onefinity Foreman Dust Boot — Abacus ChatLLM session, 2026-05-17
source: abacus 
description: Onefinity Foreman Dust Boot — Abacus ChatLLM session, 2026-05-17
source: abacus | session: abacus:7fedf1604 | date: 2026-05-17 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project
resource: agentmemory://memory/mem_myd5herz_620f6cf11fcd
tags: ["abacus", "conversation", "chatllm", "abacus-session:7fedf1604", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:31:15.294Z
source: agentmemory
strength: 7
---
# Content

Onefinity Foreman Dust Boot — Abacus ChatLLM session, 2026-05-17
source: abacus | session: abacus:7fedf1604 | date: 2026-05-17 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_2
raw: ~/data/abacus-export/raw/7fedf1604.json | transcript: /home/davec/data/abacus-export/normalized/markdown/7fedf1604.md
record-sha256: 94eb8b11 749bbecd 563e196e 513a7910 4238a593 a38be37b 106232a6 98efb874 | content-sha256: 927950fb 33f8da71 ea281899 4148d5cb f0471480 a237244a df4e8604 747d9f88
USER [2026-05-17 14:50:10]: I need to find a dust boot that is compatible with the  Onefinity Foreman automatic tool changer withan 80mm spindle

ASSISTANT [2026-05-17 14:50:44]: ### The dust boot that’s explicitly compatible (official)

**Onefinity “Suck It – SM (Gen 2) Dust Shoe (80MM Only) (EASY ATC Compatible)”**  
This is the one Onefinity labels as **EASY ATC compatible** and **80mm spindle only**:  
- Product page: [Suck It - SM (Gen 2) Dust Shoe (80MM Only) (EASY ATC Compatible)](https://www.onefinitycnc.com/product-page/suckit-sm-dust-boot-atc-compatible)

Onefinity also states the Easy ATC was designed to be used with the **Suckit SM dust shoe**, and that the **original Suckit dust boot does not work with the Easy ATC**:  
- Easy ATC announcement/details: [Onefinity CNC Easy ATC by RapidChange ATC](https://www.onefinitycnc.com/post/onefinity-eazy-atc-by-rapidchange-atc)

If you want a different hose size than the included port, Onefinity notes they provide **free 3D-printable hose adapter files**:  
- Linked from the product page to: [Suckit SM Dust Boot 3D file hose adapters FAQ](https://forum.onefinitycnc.com/t/suckit-sm-dust-boot-3d-file-hose-adapters-faq/32327)

### Other 80mm options (not explicitly stated as Easy ATC compatible on their pages)
If you’re trying to avoid Onefinity’s boot or want a different style, these are 80mm-focused alternatives you can evaluate for clearance—but you’ll want to confirm they don’t block the ATC’s tool-change motions:

- PwnCNC: [Dust Boot v10 – PwnCNC](https://pwncnc.com/products/dust-boot-v10)  
- SolaFide Designs KC: [Nighthawk for 80mm spindle with 4 inch dust collection](https://www.solafidedesignskc.com/product-page/80mm-spindle-with-4-inch-dust-collection)

### Quick clarifying question (so I don’t point you to the wrong variant)
Are you on an **Elite Foreman** (MASSO) or a **Buildbotics/Pro** controller setup—and do you want **2.5"** hose or **4"** dust collection? This mostly affects which boot/adapter setup is easiest.

USER [2026-05-17 14:56:17]: Foreman Redline 80mm with 4" hose. Are there any open-source or 3D models for such a desk bot?

ASSISTANT [2026-05-17 14:56:43]: For the **Foreman Redline + 80mm spindle + 4" hose**, there *are* some “open” / printable options, but they fall into two buckets:

### 1) Official free 3D files (adapter, not a whole boot)
The **Onefinity Suckit SM (Gen 2) ATC-compatible** dust shoe ships with a ~2.5" port, and Onefinity published **free 3D-print hose adapter files** so you can adapt it to other hose sizes (including 4" if they provide that adapter, or you can modify one).

- Adapter files thread: [Suckit SM Dust Boot 3D file hose adapters FAQ](https://forum.onefinitycnc.com/t/suckit-sm-dust-boot-3d-file-hose-adapters-faq/32327)  
- The dust shoe it’s for: [Suck It - SM (Gen 2) Dust Shoe (80MM Only) (EASY ATC Compatible)](https://www.onefinitycnc.com/product-page/suckit-sm-dust-boot-atc-compatible)

If your main goal is “**ATC-compatible + 4" hose**,” this is usually the cleanest route: use the Suckit SM and either (a) print their adapter, or (b) use a 2.5"→4" reducer.

### 2) Fully 3D-printed dust boots (community/open-source)
These exist, but compatibility with the **Easy ATC tool-change motion** varies a lot (clearance around the spindle/nut area is the usual failure point).

Quick clarification so I can point you to the *right* models and not ones that will collide during tool changes:

- Did you mean **“dust boot”** (typo as “desk bot”)?
- Do you need it to be **Easy ATC-compatible** (i.e., able to tool-change without removing the boot), or are you OK with a boot you remove/park manually?

If you answer those two, I’ll pull a short list of printable models that match **80mm + 4" hose** and your ATC requirement.

USER [2026-05-17 14:58:06]: Rapidchange ATC compatible boot with 4" hose

ASSISTANT [2026-05-17 14:58:56]: ### Best “RapidChange / Easy ATC compatible + 4” hose” path (with free 3D files)

If you want **RapidChange Easy ATC compatibility** on the Onefinity Foreman with an **80mm spindle**, the most straightforward solution is:

1) **Use the Onefinity Suckit SM (Gen 2) Dust Shoe (80mm only, Easy ATC compatible)**  
   It’s specifically designed to work with the Easy ATC and mounts to the spindle (moves with Z).  
   - Product page: [Suck It - SM (Gen 2) Dust Shoe (80MM Only) (EASY ATC Compatible)](https://www.onefinitycnc.com/product-page/suckit-sm-dust-boot-atc-compatible)

2) **Print Onefinity’s free 4” hose adapter STL for the Suckit SM**  
   Onefinity published **free adapter STLs**, including **two different 4” options** (one with a support bracket/band, and one without).  
   - Free STL thread + downloads: [Suckit SM Dust Boot 3D File Hose Adapters (FAQ)](https://forum.onefinitycnc.com/t/suckit-sm-dust-boot-3d-file-hose-adapters-faq/32327)

That gets you an **ATC-compatible boot** and a **4" connection** without having to design the whole dust shoe from scratch.

#### Practical tip for 4" hose
A 4" flex hose can be heavy/stiff—plan on **supporting the hose** (boom arm/bungee from ceiling) so it doesn’t tug the boot around during moves.

### If you want an alternative (not open-source, but purpose-built for RapidChange + 4")
Ugly Dog Woodshop’s **Sidekick ATC Dust Boot** is sold with a **4" size option** and the product description states it supports the RapidChange Easy ATC.  
- [Sidekick ATC Dust Boot – Ugly Dog Woodshop](https://uglydogwoodshop.com/products/pre-sale-sidekick-atc-dust-boot)

### If you plan to design your own
RapidChange mentions they provide **3D models of magazine sizes via their Discord** (useful for clearance checks when modeling a boot).  
- [RapidChange ATC FAQ](https://rapidchangeatc.com/faq/)

If you tell me whether you already have the **Suckit SM** (or you’re deciding), I can point you to *exactly* which STL in that Onefinity thread is the right 4" one for your setup (with/without the clamp bracket).

USER [2026-05-17 15:22:28]: I don't like any of those designs. I want to come up with a plan to design my own 3D printed dust boot. I need some help creating the 3D model, taking into account the ATC tool changer requirements and the 80mm spindle and the Onefinity Z slider. The Dust Boot is going to have to be able to travel with the Z axis and spindle and not interfere with any operation

ASSISTANT [2026-05-17 15:23:18]: You can absolutely design your own—just treat it like a **mechanism** first (clearance + motion), and a **dust shoe** second. The “ATC compatible” requirement is almost entirely about defining a **keep‑out envelope** and giving the boot a reliable way to **get out of the way during tool changes** while still traveling with Z during cutting.

### 1) Start with the constraints (what must never happen)
#### A. Hard interfaces (things you *must* fit)
- **80mm spindle** (mounting method: split clamp around spindle *or* bracket to the Onefinity spindle mount/Z slider).
- **Onefinity Z slider**: you must clear:
  - the Z slider plate edges
  - cable chain/strain relief areas
  - any protruding bolt heads, limit switch hardware, etc.
- **4" hose port** (orientation matters a lot for clearance and hose drag).

#### B. ATC “keep-out” envelope (things the boot must not enter)
You want to model a simplified “no-go volume” around:
- **collet nut** (max OD) and the full wrenching / clearance zone
- **tool shank + largest cutter** you will use (max diameter and stickout)
- the **tool rack / magazine area** during pickup/drop-off (RapidChange sequence)

Practically: create one or more **cylinders/cones** in CAD representing the swept volume of the spindle nose + tool during an ATC cycle. Your boot cannot intersect that volume.

### 2) Pick an architecture that can be ATC-friendly without manual removal
For RapidChange-style ATC, the most common DIY-friendly approach is:

#### Option A (recommended): **2-stage boot: fixed upper + liftable lower shoe**
- **Upper collar / carriage**: rigidly attached to Z (moves with spindle always)
- **Lower shoe (brush ring)**: rides on a short vertical slide (10–30 mm travel is typical)
- **Retention**: magnets or printed latch so the brush ring is stable during cutting
- **Passive lift during tool change**: add a small “lift tab” that hits a fixed stop/ramp near the tool rack, pushing the shoe upward to expose the collet/tool.

This gives you:
- Full dust collection while cutting
- Automatic clearance during tool changes
- No actuators needed

#### Option B: **Split/hinged shoe you can open**
This can work, but it’s harder to guarantee it won’t snag during ATC, and it often ends up being “semi-manual” in practice.

### 3) How to model it (parametric workflow)
Pick a CAD tool (Fusion 360 / FreeCAD / Onshape / SolidWorks / OpenSCAD). The key is **user parameters** so you can iterate fast.

I suggest modeling as 4 components:
1. **Mount / collar**
2. **Slide rails or dovetail (printed)**
3. **Floating shoe body**
4. **Brush ring + 4" port**

Then in your a

… [465 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/7fedf1604.md] …

meter list + step-by-step features):

1) Which Z slider is it exactly? (e.g., Onefinity **Z-20 / Z-16**, or a photo of the front of the Z assembly)  
2) How do you want to mount?
- Clamp around the **80mm spindle body**, or
- Bolt to the **spindle mount plate / Z slider** (preferred for repeatability)?

3) Critical spindle/tool dimensions (just caliper measurements are fine):
- Distance from **bottom of spindle mount** to **spindle nose**
- **Collet nut max OD**
- Your **largest cutter diameter**
- Your **max tool stickout** used in the ATC

4) ATC clearance context:
- How far below the spindle nose must you stay clear during tool change? (If you don’t know, we’ll design the shoe to **retract upward** by a set amount.)

5) Dust/hose preferences:
- Do you want the 4" port pointing **left/right/back**?
- Any hard limit on overall width (to avoid gantry/uprights)?

### 5) Quick sanity targets (so you don’t paint yourself into a corner)
- Design in a way that the “tool-change mode” retracts the brush ring **above the collet nut zone**
- Keep fasteners and corners away from the ATC envelope
- Plan for hose support (4" hose will pull; add a strain-relief loop point on the mount)

If you tell me **your CAD tool** and reply with the measurement list above (even rough numbers + a couple photos), I’ll propose:
- a specific mechanism (slide + magnets + lift tab geometry),
- a parameter table,
- and a step-by-step modeling sequence that won’t interfere with ATC or the Onefinity Z slider.
