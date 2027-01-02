---
type: Fact
title: Density Comparison Purple Heart Birch — Abacus ChatLLM session, 2025-12-23
sourc
description: Density Comparison Purple Heart Birch — Abacus ChatLLM session, 2025-12-23
source: abacus | session: abacus:b0fe8118b | date: 2025-12-23 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | aba
resource: agentmemory://memory/mem_myd4twe8_756b2f4b5391
tags: ["abacus", "conversation", "chatllm", "abacus-session:b0fe8118b", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:12:58.895Z
source: agentmemory
strength: 7
---
# Content

Density Comparison Purple Heart Birch — Abacus ChatLLM session, 2025-12-23
source: abacus | session: abacus:b0fe8118b | date: 2025-12-23 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1, OPENAI_GPT5_1_THINKING
raw: ~/data/abacus-export/raw/b0fe8118b.json | transcript: /home/davec/data/abacus-export/normalized/markdown/b0fe8118b.md
record-sha256: 93756622 9eb84775 e5befee6 4cccc1f8 4b6066e5 7f65de19 a045d1e4 e8d28064 | content-sha256: ba6c3f6f 710679ac bdf5d7fc c295b0e5 928dc776 786ca1d9 766b49b4 565b9c1f
USER [2025-12-23 16:14:18]: difference in density between purple heart and birch

ASSISTANT [2025-12-23 16:14:23]: Purpleheart is significantly denser than birch.

Typical oven-dry densities (at ~12% moisture):

- **Purpleheart (Peltogyne spp.)**: about **0.80–0.90 g/cm³**  
  - In pounds per cubic foot: roughly **50–60 lb/ft³**
- **Birch (usually Yellow/White Birch, Betula spp.)**: about **0.60–0.65 g/cm³**  
  - In pounds per cubic foot: roughly **37–43 lb/ft³**

### Difference in density

Using representative midpoints:

- Purpleheart ≈ **0.85 g/cm³**
- Birch ≈ **0.62 g/cm³**

**Difference ≈ 0.23 g/cm³**, meaning purpleheart is roughly **35–40% denser** than birch.

In practical terms: for the same volume, a piece of purpleheart will weigh about **one‑third heavier** than a comparable piece of birch.

If you tell me what you’re building (e.g., guitar neck, cutting board, furniture), I can translate that difference into more concrete implications (weight, strength, tool wear, etc.).

USER [2025-12-23 16:15:35]: Using this bit https://idcwoodcraft.com/products/the-mama-hog-high-performance-pro-1-2-roughing-endmill-1-shank what is the optimum setting for cutting pockets in putple heart

ASSISTANT [2025-12-23 16:16:40]: Here’s a good, **realistic starting point** for cutting pockets in purpleheart with that IDC “DEEP RIPPER” 1/2" roughing endmill, and how to push it if your machine can handle it.

IDC’s own description says this bit can run **up to 3/4" deep at ~500 ipm** in wood; purpleheart is much denser, so we scale that back and creep up.

---

### 1. If you’re on a hobby/small CNC (router, 1.5–2.5 HP, aluminum gantry)

**Goal:** Safe and fast roughing without chatter or burning.

**Starting settings (purpleheart pockets):**

- **Bit:** 1/2" IDC “DEEP RIPPER” rougher (assume 2‑flute)
- **Spindle/router speed:** **16,000–18,000 RPM**
- **Feed rate:** **160–190 ipm**  
  (≈0.0045–0.0055" chipload/tooth at 2 flutes)

  Example calculation at 17,000 RPM:  
  $$\text{Feed} = \text{Chipload} \times \text{Flutes} \times \text{RPM}$$  
  $$= 0.005 \times 2 \times 17{,}000 \approx 170\ \text{ipm}$$

- **Depth per pass (DOC):**  
  - **0.30–0.35"** per pass in purpleheart (about 60–70% of diameter)  
  - For a 0.75" deep pocket, that’s **3 passes** (0.3" + 0.3" + 0.15")

- **Stepover (for pocketing):**
  - **40–50% of diameter** → **0.20–0.25" stepover**

- **Plunge / Ramping:**
  - **Avoid straight plunges** in purpleheart if you can.
  - Use a **ramp or helical entry**:
    - Ramp feed: **60–80 ipm**
    - Ramp angle: **3–5°**

- **Finishing:**
  - Leave **0.01–0.02" radial stock** on walls & floor in your toolpath.
  - Clean up with a **straight or compression bit** at lighter settings for a clean finish.

---

### 2. If you’re on a rigid/pro CNC (3+ HP spindle, heavy gantry, good hold‑down)

You can get closer to what IDC advertises for this bit, but still back off a bit for purpleheart.

**Moderately aggressive starting point:**

- **RPM:** **18,000**
- **Feed:** **250–300 ipm**  
  (≈0.007–0.008" chipload/tooth)

- **DOC:**
  - Start at **0.50"** in purpleheart
  - If the cut sounds happy (no bad chatter, spindle load OK), test **0.60–0.75"** DOC

- **Stepover:**
  - **50–60% of diameter** → **0.25–0.30"**

- **Plunge / Ramping:**
  - Helical/ramp entry at **100–150 ipm**, **3–5°** ramp angle.

**More aggressive (only if everything is rock solid & chips look good):**

- **DOC:** up to **0.75"**
- **Stepover:** **0.30–0.35"** (60–70%)
- **Feed:** **320–380 ipm** @ 18k RPM (≈0.009–0.010" chipload)

Watch for:
- No screaming resonance
- No burning
- Chips, not dust (dust = chipload too low / RPM too high)

---

### 3. Purpleheart‑specific tips

- **Burning:**  
  - If you see burn marks, you’re likely rubbing:
    - Either **increase feed** slightly or **drop RPM** a bit (but keep chipload in a healthy range).
- **Chipping at pocket walls:**  
  - Reduce stepover a bit (e.g. 40%) and definitely do a **finish pass with a clean‑cut bit**.
- **Tool life:**  
  - Purpleheart is abrasive. The ZrCN‑coated version of this bit will help, but **chip evacuation** is critical:
    - Strong dust collection or air blast is recommended.

- **Safety:**  
  - Purpleheart dust is irritating/toxic to some people. Wear **good dust extraction and a mask/respirator**.

---

### 4. Quick recipes you can plug in

You can copy/paste one of these into your CAM as a tool setup and tweak:

**Recipe A – Hobby CNC, safer side**

- RPM: **17,000**
- Feed: **170 ipm**
- DOC: **0.30"**
- Stepover: **0.20"**
- Ramp: **70 ipm**, 3°

**Recipe B – Rigid CNC, moderate**

- RPM: **18,000**
- Feed: **270 ipm**
- DOC: **0.50"**
- Stepover: **0.25"**
- Ramp: **120 ipm**, 3–5°

**Recipe C – Rigid CNC, push it (test carefully)**

- RPM: **18,000**
- Feed: **340 ipm**
- DOC: **0.75"**
- Stepover: **0.30"**
- Ramp: **150 ipm**, 3–5°

---

If you tell me:
- Your **machine model**
- **Spindle/router** (HP and max RPM)
- Approx **pocket depth**

I can narrow this down to a single “best guess” set of numbers specifically tailored to your setup.

USER [2025-12-23 16:17:07]: 80mm redline spindle on a onefinity x50

ASSISTANT [2025-12-23 16:17:22]: Got it—80mm Redline spindle on a Onefinity X50. That’s a pretty capable hobby/ prosumer combo, but still not a heavy industrial machine, so we’ll aim for **aggressive but safe** for purpleheart.

Below are **ready‑to‑use recipes** for that exact setup with the IDC 1/2" “DEEP RIPPER” rougher and pocketing in purpleheart.

---

### Assumptions

- Spindle: **80 mm Redline**, up to ~24,000 RPM, good torque
- Machine: **Onefinity X50** (stiffer than many hobby rigs, but not an industrial gantry)
- Bit: **IDC 1/2" roughing endmill** (2‑flute)

---

### Recommended “Everyday” Pocketing Setup (Roughing)

Use this as your default for purpleheart pockets.

**Toolpath type:** Pocket / adaptive with ramp or helical entry

**Settings:**

- **RPM:** **18,000**
- **Feed rate (XY):** **180 ipm**
  - Chipload ≈  
    $$0.005 \text{ in/tooth} = \frac{180}{2 \times 18{,}000}$$  

- **Depth per pass (DOC):** **0.35"**
  - Example 0.75" deep pocket → 0.35" + 0.35" + 0.05"

- **Stepover:**
  - **45–50% of diameter** → **0.22–0.25"**

- **Plunge / Ramp:**
  - Use **ramp or helical** only (no straight plunges):
    - Ramp feed: **60–80 ipm**
    - Ramp angle: **3–5°**

- **Leave stock for finishing:**
  - **Radial (walls):** 0.01–0.02"
  - **Axial (floor):** 0.01"

Then come back with a **finishing bit** (straight or compression, 1/4" or 3/8"):

- RPM: 18,000
- Feed: 120–150 ipm
- Light full‑depth pass to clean walls and floor

---

### If It’s Cutting Easily (Step Up)

If the cut sounds smooth (no nasty chatter, no burning, machine not shaking), you can try:

**More aggressive roughing for X50 + Redline:**

- **RPM:** 18,000
- **Feed:** **220–240 ipm**
  - Chipload ≈ 0.006–0.0067"
- **DOC:** **0.45"**
- **Stepover:** **0.25–0.28"**
- Same ramp style as above

If that’s still happy, you *might* test **0.50" DOC**, but listen closely and be ready to abort if:

- Pitch gets high and “screamy”
- You see burning
- Stepper noise / lost steps / vibration increases

---

### If You Want to Be Conservative at First

Run a test in scrap hardwood using this gentler setup:

- **RPM:** 17,000
- **Feed:** **150 ipm**
- **DOC:** **0.25"**
- **Stepover:** **0.20"**
- Ramp: 50–60 ipm, 3°

Then bump **feed up in 10–20 ipm steps** until chips look good and sound is smooth; then increase DOC to 0.30–0.35".

---

### How to Judge & Tweak on the Onefinity

- **Chips vs dust**
  - Dust = chipload too low → **increase feed or lower RPM**
- **Burn marks**
  - Increase feed a bit, or reduce RPM a bit.
  - Make sure your bit is clean and sharp.
- **Machine shake / chatter**
  - Reduce **DOC first**, then stepover.
  - You can usually keep chipload where it is; just take less engagement.

---

If you tell me your **actual pocket depth and bit stick‑out**, I can give you a very specific single line like:

> “For a 0.75" deep pocket with X" stick‑out, run ___ RPM, ___ ipm, DOC ___, stepover ___.”

But you can safely start with the **180 ipm / 0.35" DOC / 0.23" stepover @ 18k** recipe and adjust from there.

USER [2025-12-23 16:18:50]: what is chiload on .25 DOC?

ASSISTANT [2025-12-23 16:19:01]: Chipload doesn’t depend on **depth of cut (DOC)**; it depends on:

- Feed rate (ipm)
- Spindle speed (RPM)
- Number of flutes

DOC affects how hard the tool/machine is working, but **it does not change the mathematical chipload**.

The basic formula is:

$$
\text{Chipload} = \frac{\text{Feed (ipm)}}{\text{RPM} \times \text{Flutes}}
$$

So for your 1/2" “DEEP RIPPER” (2‑flute), some examples at **0.25" DOC** (or any DOC):

- At **18,000 RPM, 150 ipm**:  
  $$\text{Chipload} = \frac{150}{18{,}000 \times 2} \approx 0.0042"$$

- At **18,000 RPM, 180 ipm**:  
  $$\text{Chipload} = \frac{180}{18{,}000 \times 2} = 0.005"$$

- At **18,000 RPM, 220 ipm**:  
  $$\text{Chipload} = \frac{220}{18{,}000 \times 2}

… [4275 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/b0fe8118b.md] …


- Example: **18,000 RPM, 180–220 ipm** with a 2‑flute bit  
  $$\text{Chipload} \approx \frac{180–220}{18{,}000 \times 2}$$

The **DOC and stepover** then control how much total load your machine actually sees. On your X50 in purpleheart:

- Healthy roughing DOC: **0.30–0.45"**  
- Healthy stepover: **40–55% of diameter** (0.20–0.28")

---

### 5. Practical way to dial it in

When you’re unsure:

1. **Pick an RPM** (e.g., 18,000).
2. **Set a reasonable DOC & stepover**
   - Say **0.25" DOC**, **0.20–0.25" stepover** to start.
3. **Start with a safe feed** (e.g., 150 ipm).
4. **Watch and listen**, then:
   - If you see **dust, burning, high‑pitch whine** → **speed feed up** (or lower RPM).
   - If you see **shaking, deep growl, big load** → **reduce DOC or feed a bit**.

---

### 6. Short summary in plain terms

- **Too slow / too light a cut** = rubbing:
  - Burns wood, dulls bit, makes dust, poor finish.
- **Too fast / too heavy a cut** = overload:
  - Chatter, inaccurate cuts, possible bit break, lost steps.

You want that middle ground where:
- Chips are coming off like **small shavings**, not dust.
- The **sound is steady** — working, but not screaming or thumping.
- The **machine isn’t shaking** and the spindle doesn’t bog.

---

If you send me:
- The **exact RPM**, **feed**, **DOC**, and **stepover** you’re planning for purpleheart,
I can tell you: “That’s likely rubbing” or “That’s getting risky,” and suggest a tweak to bring it into the sweet spot for your Onefinity.
