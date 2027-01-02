---
type: Fact
title: Snapmaker Luban Print Settings — Abacus ChatLLM session, 2026-04-04
source: abac
description: Snapmaker Luban Print Settings — Abacus ChatLLM session, 2026-04-04
source: abacus | session: abacus:15f8af24d5 | date: 2026-04-04 | messages: 12
deployment: ChatLLM Deployment (8c5cbe314) | abacus_pr
resource: agentmemory://memory/mem_myd5c6ls_ee086c200f56
tags: ["abacus", "conversation", "chatllm", "abacus-session:15f8af24d5", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:27:12.437Z
source: agentmemory
strength: 7
---
# Content

Snapmaker Luban Print Settings — Abacus ChatLLM session, 2026-04-04
source: abacus | session: abacus:15f8af24d5 | date: 2026-04-04 | messages: 12
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_3_INSTANT
raw: ~/data/abacus-export/raw/15f8af24d5.json | transcript: /home/davec/data/abacus-export/normalized/markdown/15f8af24d5.md
record-sha256: c3985a42 71a57add 487e7ae4 d936d8cf 9a81e74c 24578fec 45944a54 a2dfe152 | content-sha256: 7a6cb3cc be6cc62e ec696a03 284cfab5 14411232 5819e2e6 10a95ba0 6263938a
USER [2026-04-04 19:47:21]: in Snapmaker Luban what setting should I use to print this image?

ASSISTANT [2026-04-04 19:47:31]: You’re in the right place (Greyscale mode), but for something this detailed (fine feathers + shading), the default settings won’t give the best result. Here’s what to change in Snapmaker Luban:

### ✅ Recommended Settings (for laser engraving)

#### Processing Mode
- **Greyscale ✅ (keep this)**
- Algorithm: **Jarvis** (better detail than Atkinson for images like this)
- Greyscale Conversion: **Luma (fine)** or keep Luma

#### Image Adjustments
- **Contrast:** ~60–75  
  (boosts feather definition)
- **Brightness:** ~45–55  
  (slightly darker helps detail pop)
- **White Clip:** ~240–250  
  (avoid washing out highlights)

#### Power & Speed (CRITICAL)
Depends on your material, but starting points:

**Wood (basswood / plywood):**
- Power: **70–90%**
- Speed: **800–1200 mm/min**

**Leather:**
- Power: **40–60%**
- Speed: **1000–1500 mm/min**

**Coated metal (laser marking spray):**
- Power: **100%**
- Speed: **300–600 mm/min**

#### Line Interval (Resolution)
- **0.08–0.12 mm**
  - 0.08 = higher detail (slower)
  - 0.10 = good balance ✅

#### Passes
- **1 pass only**

---

### 🔧 Key Improvements for THIS image
- Switch **Atkinson → Jarvis** (biggest upgrade)
- Slightly **increase contrast**
- Use **tight line interval (0.08–0.10)** for feather detail

---

### ⚠️ Common Mistake
If it comes out:
- **Too dark / muddy** → lower power or increase speed  
- **Too faint** → increase power or decrease speed  
- **Loss of detail** → your line interval is too large OR contrast too low

---

If you tell me:
- your exact Snapmaker model (10W, 20W, etc.)
- material you’re engraving on

…I can dial in near-perfect settings for you 👍

USER [2026-04-04 19:49:46]: to be engraved on 1/8" colored plywood, black over white

ASSISTANT [2026-04-04 19:49:56]: Nice — black-over-white ply is perfect for this kind of image. You’re basically trying to **remove just the black layer cleanly without burning into the white**, so control is everything.

Here’s a dialed-in setup specifically for that:

---

### ✅ Processing Settings (Luban)

- **Mode:** Greyscale ✅  
- **Algorithm:** **Jarvis** (switch from Atkinson)  
- **Contrast:** **65–75**  
- **Brightness:** **50**  
- **White Clip:** **245**

👉 This keeps feather detail but avoids blowing out highlights.

---

### ✅ Laser Settings (for black-coated plywood)

#### If you have a **10W module**
- **Power:** **35–50%**
- **Speed:** **1200–1800 mm/min**
- **Line Interval:** **0.08–0.10 mm**
- **Passes:** 1

#### If you have a **20W / 40W module**
- **Power:** **20–35%**
- **Speed:** **1500–2500 mm/min**
- **Line Interval:** **0.08–0.10 mm**
- **Passes:** 1

---

### 🎯 What you’re aiming for
- Black layer removed → white shows through  
- Minimal brown burn on the white layer  
- Fine feather detail preserved

---

### 🔧 Fine tuning (this matters a LOT)

Run a **small test square first**:
- If white looks **brown/yellow** → lower power OR increase speed  
- If black isn’t fully removed → increase power slightly  
- If details look “blobby” → lower power + tighten line interval

---

### 🔥 Pro tip (big difference)
Turn **Air Assist ON but low**:
- Helps keep the white layer clean
- Prevents soot from re-depositing

---

### ⚠️ Important
Greyscale works well, but for **super crisp logos/art like this**, sometimes:
- **Dither (Jarvis)** can give cleaner edges than true greyscale shading

If your result looks a bit “muddy,” try:
→ Switch to **B&W (Dither) + Jarvis**

---

If you want, I can tune it even tighter if you tell me:
- your exact Snapmaker (A250, Artisan, etc.)
- whether the plywood is glossy or matte coated

That changes things more than people expect.

USER [2026-04-04 19:50:12]: 40W laser

ASSISTANT [2026-04-04 19:50:22]: Perfect — 40W gives you a lot of headroom, so the key is **not overpowering the thin black layer**.

Here’s a **tight, reliable setup** for black-over-white plywood:

---

### ✅ Luban Image Settings
- **Mode:** Greyscale  
- **Algorithm:** **Jarvis** (switch this 👍)  
- **Contrast:** **70**  
- **Brightness:** **50**  
- **White Clip:** **245**

---

### ✅ Laser Settings (40W — optimized)

- **Power:** **22–28%** ✅ *(start at 25%)*  
- **Speed:** **1800–2200 mm/min** *(start at 2000)*  
- **Line Interval:** **0.08 mm** *(important for feather detail)*  
- **Passes:** 1  
- **Air Assist:** ON (low)

---

### 🎯 What this does
- Cleanly removes the **black coating only**
- Keeps the **white layer bright (not scorched)**
- Preserves the fine feather gradients

---

### 🔧 Quick calibration (do this once)
Run a small test grid:
- **20% / 25% / 30% power** at same speed

Then:
- If white looks **tan/burned** → drop to ~22%  
- If black isn’t fully gone → bump to ~28–30%  
- If detail looks “thick” → keep power low but **don’t increase it**—detail loss = too much burn

---

### ⚠️ Big tip for THIS image
This eagle has a lot of **midtones**. If your result looks muddy:

👉 Try this instead:
- Switch to **B&W → Jarvis dithering**

Why:
- Dither = **crisper feather edges**
- Greyscale = smoother but can slightly overburn coating

---

### 🧠 Pro trick (what experienced users do)
Do **two versions**:
1. Greyscale (your current setup)
2. B&W Jarvis

Pick the one that looks best on your material — black-coated ply varies a lot.

---

If you want, I can:
- convert your exact image into a **pre-optimized Luban-ready version**
- or show you **exact before/after differences (greyscale vs dither)** so you don’t waste material

USER [2026-04-04 19:51:25]: what preset to use?

ASSISTANT [2026-04-04 19:51:34]: Luban doesn’t have a perfect “one-click” preset for **black-over-white plywood**, so don’t rely on the defaults—they’re usually too strong for this material.

### ✅ Use this preset as your base:
- **Material:** *Plywood*  
- **Process:** *Greyscale*  

👉 Then **manually override** the important parts:

### 🔧 Override these settings (for 40W)
- **Power:** set to **25%** (default is too high ❌)  
- **Speed:** **2000 mm/min**  
- **Line Interval:** **0.08 mm**  
- **Passes:** 1  

---

### ⚠️ Why not just use the preset as-is?
The built-in plywood preset is designed for:
- deeper engraving or cutting  
- not for removing a thin painted layer  

So if you leave it stock, you’ll get:
- burned/yellowed white  
- loss of fine feather detail  

---

### ✅ Alternative preset (sometimes better)
You can also start with:
- **Material:** *Basswood*

Then still override power/speed the same way.

---

### 👍 Simple rule
Think of it like this:
- Preset = **just a starting template**
- Your real settings = **low power + high speed**

---

If you want the easiest path:
👉 I’d actually run **B&W (Jarvis) instead of Greyscale** for this specific eagle—it usually comes out sharper on coated ply.

Want me to show exactly how it’ll look before you engrave?

USER [2026-04-04 19:53:43]: I created a preset, what settings?

ASSISTANT [2026-04-04 19:53:51]: Nice — you’re in the right preset (**Plywood → Colored**). Now just fix the values, because the defaults in your screenshot are way too aggressive (100% power / 120 mm/min will burn straight through).

### ✅ Set your preset to this (40W, black-over-white ply)

#### Speed
- **Work Speed:** `2000 mm/min` ✅ *(change from 120 — huge difference)*  
- Jog Speed: leave at `3000`

#### Power
- **Laser Power:** `25%` ✅ *(critical change from 100%)*  
- Constant Power Mode: ✅ ON  
- Half Diode Mode: ❌ OFF  

#### Pass
- Number of Passes: `1`  
- Initial Height Offset: `0`

#### Air Assist
- ✅ ON (good as-is)

---

### 🔧 Then in the main screen (not preset)
Make sure:
- **Line Interval:** `0.08 mm`
- **Mode:** Greyscale → **Jarvis**

---

### ⚠️ Why this matters
Right now your preset would:
- scorch the white layer  
- lose all feather detail  
- possibly cut into the wood  

These new values:
- just remove the black coating  
- keep whites clean  
- preserve detail

---

### ✅ Optional tweak after first test
- Too light → bump to **28–30% power**
- Too dark/burnt → drop to **20–22%**

---

If you want a “set it and forget it” version, I can give you a **second preset for B&W Jarvis** that often looks even sharper on this exact eagle.

USER [2026-04-04 19:55:14]: you forgot Method, fill or on path?

ASSISTANT [2026-04-04 19:55:20]: Good catch — this part matters a lot.

### ✅ Use: **Fill (NOT On Path)**

#### Why:
- **Fill** = raster engraving (scans line by line) → required for images like your eagle  
- **On Path** = vector outline only → you’d lose all shading and feather detail ❌

---

### ✅ Correct combo for your job
- **Method:** ✅ **Fill**
- **Mode:** Greyscale (or B&W Jarvis)
- **Line Interval:** 0.08 mm

---

### ⚠️ If you accidentally use “On Path”
You’ll get:
- just thin outlines  
- no shading  
- looks like a coloring book version of the eagle  

---

### 🧠 Extra tip
- Use **Fill only** (don’t combine with “On Path”)
- This image is already raster — no need for vector tracing

---

If you want the absolute best result:
👉 I’d still recommend trying **Fill + B&W (Jarvis)** once — it often beats greyscale on coated plywood for crispness.
