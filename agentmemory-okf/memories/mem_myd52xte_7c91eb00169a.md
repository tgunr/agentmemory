---
type: Fact
title: Feed and Speed Settings — Abacus ChatLLM session, 2026-02-11
source: abacus | se
description: Feed and Speed Settings — Abacus ChatLLM session, 2026-02-11
source: abacus | session: abacus:c7169331b | date: 2026-02-11 | messages: 12
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: c
resource: agentmemory://memory/mem_myd52xte_7c91eb00169a
tags: ["abacus", "conversation", "chatllm", "abacus-session:c7169331b", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:19:59.836Z
source: agentmemory
strength: 7
---
# Content

Feed and Speed Settings — Abacus ChatLLM session, 2026-02-11
source: abacus | session: abacus:c7169331b | date: 2026-02-11 | messages: 12
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, OPENAI_GPT5_2_THINKING_HIGH, OPENAI_GPT5_2
raw: ~/data/abacus-export/raw/c7169331b.json | transcript: /home/davec/data/abacus-export/normalized/markdown/c7169331b.md
record-sha256: dc186434 82a9aa79 577368b3 ee4fd248 4e8ac70b 847721ea 8f4f2871 52798243 | content-sha256: 04e24657 4057fc8c dc594df5 1c621d8a 1523d992 909223ab 3b427fb4 4c36d304
USER [2026-02-11 17:13:53]: Explain the Feed and Speed settings in this tool

ASSISTANT [2026-02-11 17:15:11]: Based on the provided image of the **Tool Database** for the **Laser Cutter 64 (0.006") 0.25**, here is an explanation of the **Feeds and Speeds** settings:

#### Power (100%)
This setting determines the intensity of the laser beam during the operation. At 100%, the laser is firing at its maximum available strength (64 Watts, as noted in the Geometry section) to cut through the material.

#### Feed Units (mm/min)
This dropdown defines the measurement system for the movement speed. In this case, it is set to millimeters per minute, which is standard for laser operations to ensure precise control over how long the beam dwells on a specific spot.

#### Move Speed (800 mm/min)
This is the actual speed at which the laser head moves across the material while cutting. 
*   **Higher speeds** result in less heat being applied to the material, which can prevent charring but may not cut all the way through.
*   **Lower speeds** apply more heat, allowing for deeper cuts but increasing the risk of burning or wider kerf.

#### Maximum Burn Rate (150 mm/min)
This setting is typically used to limit the speed during specific maneuvers, such as grayscale engraving or detailed work where the laser needs to modulate its intensity. It ensures the machine does not exceed a speed where the laser can no longer effectively "burn" or mark the material as intended.

#### Tool Number (1001)
While not a speed or power setting, this is the unique identifier for this specific laser configuration in your database. It helps the software (likely Vectric VCarve or Aspire) track which tool is being used for specific toolpaths.

USER [2026-02-11 17:17:23]: I'm not understanding Move Speed vs Max Burn Rate, explain it with examples and when and how to set it up. Is it need in all situations?

ASSISTANT [2026-02-11 17:18:50]: In Vectric’s **Laser Cutter** tool definition, those two fields are meant to separate **how fast you travel when *not* firing** vs **how fast you move when you *are* firing**.

### Move Speed vs Maximum Burn Rate (plain meaning)

#### **Move Speed**
- The speed used for **positioning moves** between cuts/marks—i.e., **laser OFF** moves.
- Goal: **waste as little time as possible** moving around without affecting cut quality.

Think: “How fast can my machine safely *travel* from shape A to shape B?”

#### **Maximum Burn Rate**
- The speed used for **burning moves**—i.e., **laser ON** (cutting, scoring, vector engraving).
- Goal: match the material so you get the desired result (cut through / clean score / proper darkness) without excessive char.

Think: “How fast can I go while still getting the burn/cut I want at this power?”

In your screenshot you have:
- **Move Speed = 800 mm/min**
- **Maximum Burn Rate = 150 mm/min**

So it will *travel* much faster than it *cuts*.

### Examples (why they’re different)

#### Example 1: Cutting multiple parts on one sheet
Say your job has:
- 2000 mm of actual cutting path
- 1500 mm of travel between shapes

If **Max Burn Rate = 150 mm/min**:
- Cutting time ≈ 2000 / 150 = **13.3 min**

If **Move Speed = 800 mm/min**:
- Travel time ≈ 1500 / 800 = **1.9 min**

If you accidentally set Move Speed also to 150:
- Travel time becomes **10 min**
- Same cut quality, but job takes much longer.

#### Example 2: Score lines + cut outline
You might want:
- **Score**: faster (lighter mark) or lower power
- **Cut**: slower (to go through)

You’d typically create **two laser tools**:
- “Plywood 3mm – Score” (higher burn rate and/or lower power)
- “Plywood 3mm – Cut” (lower burn rate and/or higher power / multiple passes)

Move Speed can stay the same for both.

### How to set them up (practical workflow)

#### 1) Set **Maximum Burn Rate** from a material test
This is the important one.
- Pick a power (often start lower than 100% if you can)
- Run a small test (same thickness/material)
- Increase speed until it *stops* cutting cleanly (or engraving gets too light), then back off.

Result becomes your **Max Burn Rate** for that operation.

#### 2) Set **Move Speed** as fast as your machine can travel *reliably*
- Increase it until you see issues like harsh shaking, missed position, or your machine/controller can’t keep up.
- Then reduce a bit for margin.

Move speed affects **time**, not burn quality—*unless* your laser isn’t fully turning off during travel (more on that below).

#### 3) Verify what your post-processor/controller actually does
This is key: **behavior can be post-processor dependent**.
- Export a small toolpath and open the G-code.
- You’re looking for two distinct behaviors:
  - Travel moves with laser off (often `G0` or fast `G1` without laser enable)
  - Burn moves with laser on (often `G1 F...` plus `M3/M4` + power `S...`)

If your post outputs only one feed everywhere, then Move Speed may not behave like you expect.

### Is it needed in all situations?

- **Maximum Burn Rate:** effectively *yes* (you always need a burn feed for laser-on moves).
- **Move Speed:** not always critical.
  - If your job is one continuous path with little repositioning, it barely matters.
  - Some controllers use true “rapids” (`G0`) and ignore a move feed anyway.
  - But for jobs with lots of separate shapes, a proper Move Speed can save **a lot** of time.

### A common “gotcha”
If you notice **faint scorch lines during travel**, the issue usually isn’t Move Speed—it’s that the laser isn’t fully off (or there’s a delay). In that case:
- Move Speed being high can *make the artifact longer/shorter depending on lag*, but the real fix is in the **post/controller laser on/off behavior** (lead-in/out, delays, M-codes, etc.).

If you tell me what laser/controller you’re posting for (e.g., LightBurn-style GRBL, Ruida, Marlin, etc.) and whether you’re **cutting vectors** or **engraving**, I can tell you what these fields map to in the G-code and give a recommended starting range for Move Speed and Burn Rate.

USER [2026-02-11 17:25:20]: What should I use for a 64 watt laser on a onefinity Forman CNC cutting and engraving 3mm colored plywood

ASSISTANT [2026-02-11 17:25:38]: For a **64-watt laser** (which is quite powerful for a diode or a mid-range CO2) on a **Onefinity Foreman** (a very rigid, capable machine), your current settings in the screenshot are actually quite **conservative (slow)**. 

Because the Onefinity uses a GRBL-based controller (Buildbotics or Masso depending on your version), it handles high travel speeds very well.

Here are recommended starting points for **3mm Colored Plywood**:

### 1. Cutting (Full thickness)
Colored plywood often has tougher glues or finishes that require more "punch" than standard birch.
*   **Power:** 100%
*   **Maximum Burn Rate:** **300 – 500 mm/min**
*   **Passes:** 1 pass (A 64W laser should easily clear 3mm in one go at this speed).
*   **Move Speed:** **3000 – 5000 mm/min** (The Foreman can handle this easily for travel).

### 2. Vector Engraving / Scoring (Lines)
This is for drawing "outlines" or text without cutting through.
*   **Power:** 30% – 40%
*   **Maximum Burn Rate:** **1000 – 1500 mm/min**
*   **Move Speed:** **3000 – 5000 mm/min**
*   *Note: If the lines are too dark/charred, increase the Burn Rate speed rather than lowering power too much, as lasers are more stable at 20%+ power.*

### 3. Raster Engraving (Filling in shapes/images)
*   **Power:** 20% – 40%
*   **Maximum Burn Rate:** **2000 – 3000 mm/min**
*   **Move Speed:** **4000 – 5000 mm/min**
*   *Note: For high-speed engraving, ensure your "Acceleration" settings in the Onefinity controller are tuned so the machine doesn't shake at the turn-arounds.*

---

### Comparison: Your Current vs. Recommended
| Setting | Your Screenshot | Recommended (Cut) | Why? |
| :--- | :--- | :--- | :--- |
| **Move Speed** | 800 mm/min | **4000 mm/min** | 800 is "crawling" for a Foreman. You are wasting minutes of project time just moving the head. |
| **Max Burn Rate** | 150 mm/min | **400 mm/min** | At 150 mm/min and 64W, you will likely see heavy charring/burning on 3mm wood. Speeding up gives a cleaner edge. |

### How to set it up in Aspire/VCarve:
1.  **Create Two Tools:** Don't try to use one tool for everything. Create one named `Laser 64W - 3mm Cut` and another named `Laser 64W - Score`.
2.  **The "Kerf" Value:** In your screenshot, it is `0.006"`. This is a good starting point for a 64W beam. If your parts fit too loosely, increase this to `0.007"` or `0.008"`.
3.  **Run a "Power/Speed Scale":** Before a big project, draw five small 10mm squares. Set each to a different **Maximum Burn Rate** (e.g., 200, 300, 400, 500, 600). See which one gives the cleanest cut with the least "soot" on the edges.

**Pro Tip for Onefinity:** Ensure your **Post Processor** is set to the "Onefinity Laser" or "GRBL Laser" version. If you use the standard "Onefinity Wood" post-processor, it may not handle the laser power commands (`S` commands

… [8554 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/c7169331b.md] …


*   **Smallest Size:** **1/16" (1.5mm) tall.**
*   **The Limit:** Because the laser beam is tiny (approx. 0.006"), you can create incredibly small text. 
*   **Warning:** In 3mm plywood, if you **cut** text this small, the "centers" of letters like 'e', 'a', and 'o' will turn to ash and fall out. For very small text, always **Score** or **Engrave**, never Cut.

#### **V-Bit (60° or 90°)**
*   **Smallest Size:** **1/4" (6mm) tall.**
*   **The Limit:** Even though a V-bit has a sharp point, wood fibers are brittle. If you try to carve a serif font smaller than 1/4", the tiny "islands" of wood (like the middle of an 'a') will often chip or "blow out" because the wood can't hold that much detail.
*   **Tip:** Use a **60° bit** for smaller text rather than a 90°. The steeper angle goes deeper without getting as wide, which helps keep small letters from merging together.

---

### Summary Table for Text

| Method | Look | Min Size | Best Font Type |
| :--- | :--- | :--- | :--- |
| **Laser Score** | Thin Outline | 1/16" | Single-line or Sans Serif |
| **Laser Cut** | 3D / Cutout | 1/2" | Bold / Blocky (to prevent charring) |
| **V-Carve** | Chiseled / 3D | 1/4" | Serif (Classic look) |

**Pro-Tip for Small Text:** If you are using the laser on colored plywood, **Vector Scoring** is usually the best choice for small text because it burns through the colored top layer to reveal the lighter wood underneath, creating high contrast without the risk of the wood catching fire or chipping.
