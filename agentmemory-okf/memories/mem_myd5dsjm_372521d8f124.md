---
type: Fact
title: Rotary Axis Toolpath Issue — Abacus ChatLLM session, 2026-04-22
source: abacus |
description: Rotary Axis Toolpath Issue — Abacus ChatLLM session, 2026-04-22
source: abacus | session: abacus:cb2f9df1e | date: 2026-04-22 | messages: 80
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project
resource: agentmemory://memory/mem_myd5dsjm_372521d8f124
tags: ["abacus", "conversation", "chatllm", "abacus-session:cb2f9df1e", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:28:27.159Z
source: agentmemory
strength: 7
---
# Content

Rotary Axis Toolpath Issue — Abacus ChatLLM session, 2026-04-22
source: abacus | session: abacus:cb2f9df1e | date: 2026-04-22 | messages: 80
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_3_INSTANT, CLAUDE_V4_6_SONNET, CLAUDE_V4_6_SONNET_LOW, GEMINI_3_FLASH, OPENAI_GPT5_2
raw: ~/data/abacus-export/raw/cb2f9df1e.json | transcript: /home/davec/data/abacus-export/normalized/markdown/cb2f9df1e.md
record-sha256: 86f554ee b7a7bfe4 b97a35c3 839bc4a4 b436f527 fa7a5aca b1a8086f 959d949e | content-sha256: 1b9a5910 c1e3fc56 e4295b81 c38e1c1f 3887f604 64c3c7b2 60ea529f 8a2bf939
USER [2026-04-22 14:40:50]: I have a piece of 2.75 in square stock in the rotary. I set the Z origin to the top of the highest corner of the stock. The toolpath, when it starts, goes to 38.433 on the A axis. I don't understand why this is happening.

ASSISTANT [2026-04-22 14:41:10]: This is actually expected behavior from Aspire’s rotary “Wrap Y” strategy — it just looks weird the first time you see it.

### What’s going on
Right at the start of your file:
```
G0X0.0000A0.0000
...
G0X0.0000A38.4075
```

So the machine **does start at A = 0**, then immediately indexes to **A ≈ 38.4°** before cutting.

### Why 38.4° specifically
Aspire is **not starting at a corner** of your square stock. It is starting at the **first calculated toolpath slice** based on:

- your **wrapped model geometry**
- your **stepover / pass spacing**
- and how Aspire distributes passes around 360°

In your file you can see a pattern:
- 38.4°
- 128.4°
- 218.4°
- 308.4°

That’s **every 90° + an offset (~38.4°)**

So Aspire is:
- dividing the rotary into quadrants
- then offsetting the start so the passes are centered on the geometry, not aligned to A=0

### Key point (this is the important one)
👉 **A=0 in Aspire ≠ “corner of your square stock” unless you explicitly set it that way**

Aspire doesn’t know or care about your “highest corner” when calculating A.
It only knows:
- the **unwrapped model position**
- and the **centerline of the rotary**

### Why this can feel wrong in your setup
You said:
> Z zero is top of the highest corner

That’s fine for Z, but:
- your **A zero is just wherever you indexed the rotary**
- Aspire is assuming A=0 corresponds to a specific angular position of the model

If those don’t match → the first move looks arbitrary (like 38°)

### When this becomes a problem
This only matters if:
- you need a **specific face or corner to align with A=0**
- or you’re doing **indexed multi-sided work**

If you’re just rounding → it will still cut correctly

### How to make it start where YOU expect

#### Option 1 (most common fix)
Rotate your model in Aspire so the “start” aligns with A=0

- In Aspire: use **Rotate 3D Model**
- Spin it around the Z axis until the seam lands where you want
- Recalculate toolpath

#### Option 2 (machine-side fix)
Manually rotate your stock so:
- the desired face aligns with **A ≈ 38.4°**
- then zero A there

Not ideal, but works

#### Option 3 (best practice for square-to-round)
- Treat A=0 as **center of a face**, not a corner
- Design/model with that assumption

### One more subtle thing
You’re using:
```
(Onefinity Redline WrapY (inch))
```

That post:
- converts Y → A using circumference math
- which can introduce offsets depending on your **material diameter setting in Aspire**

If your **job setup diameter ≠ actual stock geometry**, you’ll see angular offsets like this

### Quick sanity check
In Aspire, check:
- **Job Setup → Wrapped Job**
- What is your **Diameter set to?**

For 2.75" square stock:
- If you're rounding → diameter should usually be **2.75"**
- If it's something else → that can shift angular mapping

---

### Bottom line
Nothing is wrong with your machine.

That 38.4° move is:
👉 Aspire choosing where the toolpath begins based on its math — not your physical stock corner.

---

If you want, I can show you exactly how to force Aspire to start at A=0 (cleanly, not hacked), which makes setups way more predictable on the Onefinity.

USER [2026-04-22 14:43:41]: show exactly how to force Aspire to start at A=0

ASSISTANT [2026-04-22 14:44:01]: There's no single "force start at A=0" button in Aspire, but here's the cleanest method:

---

### The Real Fix: Align Your Model's Seam to A=0

The toolpath starts where Aspire places the **seam** of the wrapped job. You need to control where that seam lands.

#### Step 1 — Check Your Wrapped Job Setup
- **Job Setup → Wrapped Rotary Job**
- Confirm your diameter matches your stock (2.75")
- Note which axis is your rotation axis (Y-wrap in your case)

#### Step 2 — Identify Where Aspire Puts the Seam
By default, Aspire places the seam at **Y=0** in the unwrapped flat model, which maps to **A=0** on the machine.

The problem: your geometry may not start at Y=0 — it may be centered or offset.

#### Step 3 — Move Your Vectors/Model to Start at Y=0
In the 2D view:
1. **Select all** your vectors/components
2. Open **Transform Objects** (F4)
3. Check the Y position of the leftmost edge of your design
4. Move everything so the **left edge sits exactly at Y=0**

This forces the seam — and therefore the toolpath start — to A=0.

#### Step 4 — Recalculate the Toolpath
After repositioning:
- Recalculate your rounding toolpath
- Preview it — the first A move should now be **A=0** or very close

---

### Alternative: Edit the G-Code Directly (Quick Hack)

If you just want the machine to start at A=0 without redesigning:

Find this in your `.ngc` file:
```gcode
G0X0.0000A38.4075
```
Change it to:
```gcode
G0X0.0000A0.0000
```

⚠️ **Caution:** This only works cleanly for a **rounding pass** where the start angle doesn't matter geometrically. Do **not** do this for a patterned or indexed carve — it will shift your design angularly on the stock.

---

### Best Practice for Square Stock Rounding

Since you're rounding 2.75" square stock:

- The **4 corners are at 45°, 135°, 225°, 315°** from center of each face
- A=0 should ideally align with the **center of a flat face**
- When you zero A on the machine, rotate the stock so a **flat face is pointing straight up** (toward the spindle), then zero A there

This makes Aspire's math and your physical stock agree from the start.

---

### Summary of the Clean Workflow

| Step | Action |
|------|--------|
| 1 | In Aspire, move design so left edge = Y=0 |
| 2 | Recalculate toolpath |
| 3 | On machine, rotate stock so flat face points up |
| 4 | Zero A at that position |
| 5 | Run — first move will be A=0 |

USER [2026-04-22 15:22:38]: I changed the stock setting to be 24 inches and 2.5 diameter. So I set my Z to the corner for the Z zero origin. I rotated the stocks so that a flat face was up and set that as A zero. The machine just barely cut two of the corners about an eighth of an inch and did not go down to 2.5.

ASSISTANT [2026-04-22 15:22:52]: Yeah — this is a classic rotary setup mismatch. What you’re seeing makes sense given how Aspire calculates depth.

### The core issue
You told Aspire:
- **Diameter = 2.5"**

But your actual stock is:
- **2.75" square**

And you set:
- **Z zero = top of a corner**

Those three things conflict.

---

### What Aspire thinks vs reality

#### Aspire thinks:
- Material is a **perfect 2.5" cylinder**
- Radius = **1.25"**
- Z=0 is at the surface of that cylinder

#### Reality:
- Your corner is at radius:
  
$$
\frac{2.75}{\sqrt{2}} \approx 1.944"
$$

So your corner is **~0.694" higher** than Aspire expects.

---

### What happened during the cut
Because you zeroed Z on the **corner**:

- Aspire tries to cut down to radius **1.25"**
- But your zero is too high
- So the tool barely touches the corners (~1/8" like you saw)
- It never reaches the intended round diameter

---

### Two correct ways to fix this

You need to pick ONE method and stay consistent:

---

## ✅ Method 1 (Best / Standard): Zero to Centerline

### In Aspire:
- Set **Diameter = 2.5"** (your target round size)

### On machine:
- Set **Z zero to the center of rotation**

👉 This is the correct way for rotary machining.

#### How to do it on a square:
- Measure from top of flat face to center:
  
$$
\frac{2.75}{2} = 1.375"
$$

- Use a spacer block or probe offset
- Set Z zero **1.375" below the top face**

---

## ✅ Method 2 (What you tried, but must match settings)

If you want to zero on the **corner**, then:

### In Aspire:
- Set **Diameter = 2.75"** (NOT 2.5)

Now Aspire matches your physical stock envelope.

Then:
- Run the rounding toolpath → it will actually remove material down to round

---

### Why your current setup failed

You mixed:
- **Z zero = corner (based on 2.75 stock)**
- **Aspire diameter = 2.5 (finished size)**

That mismatch caused the shallow cut.

---

### Important concept (this will save you headaches)

In rotary:

👉 **Z zero MUST match the diameter you tell Aspire**

| If Z zero is… | Aspire diameter should be… |
|------|----------------|
| Centerline | Final diameter |
| Outer surface (round) | Actual round diameter |
| Corner of square | Diagonal envelope (square size) |

---

### What I recommend for you

Since you're doing square → round:

👉 Use **Method 2 for roughing**
- Diameter = **2.75**
- Z zero = **corner (easy setup)**

Then optionally:
👉 Finish pass:
- Switch to **Diameter = 2.5**
- Re-zero Z to centerline
- Light finishing pass

---

### Quick sanity check for next run
Before cutting, preview:
- The tool should clearly remove **all four corners fully**
- Not just skim them

---

If you want, I can walk you through the exact Aspire toolpath setup for a perfect square-to-round (including stepov

… [101655 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/cb2f9df1e.md] …

n show you the **exact Aspire settings for a proper 2-pass workflow**:
1. Rough square → round
2. Clean finish pass

That’ll eliminate all this weird Z behavior permanently.

USER [2026-04-23 21:53:31]: After setting the cut depth to zero

ASSISTANT [2026-04-23 21:53:40]: **Now this G-code is 100% correct.**

Every cut line in this file now commands exactly what a finish pass should:
`G1 Z1.1250 F40.0`

### Why this is the "Perfect" G-code:
1.  **Z-Position:** Since your Z-Zero is the Centerline, and your target diameter is 2.25", the mathematical radius is **1.125**. This G-code tells the tool to stay exactly at that 1.125" distance from the center.
2.  **Safety:** Your `Safe Z` is `2.0450`. Since the corners of a 2.75" square are at `1.944`, the tool will clear the stock by about `0.10"` during rapid moves, which is tight but safe for a finish pass on a part that is already mostly round.
3.  **Feed Rates:** It is plunging at `40 ipm` and cutting at `120 ipm`, which are solid rates for an end mill in wood.

### How to use this for your 2.25" Finish:
*   Make sure you have physically zeroed your Z-axis to the **exact center** of your rotary axis on the machine.
*   Once zeroed, this file will skim the surface and give you a perfectly smooth 2.25" cylinder.

**The "Z=0" mystery is solved:** By setting Cut Depth to 0.0 with a Centerline Zero, you finally aligned Aspire's math with the physical reality of the tool standing on the surface of the cylinder. Great job catching that!
