---
type: Fact
title: Engraving Acrylic with Diode Lasers — Abacus ChatLLM session, 2026-02-13
source:
description: Engraving Acrylic with Diode Lasers — Abacus ChatLLM session, 2026-02-13
source: abacus | session: abacus:100885d42d | date: 2026-02-13 | messages: 22
deployment: ChatLLM Deployment (8c5cbe314) | abac
resource: agentmemory://memory/mem_myd53sw5_cbba870992b7
tags: ["abacus", "conversation", "chatllm", "abacus-session:100885d42d", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:20:40.636Z
source: agentmemory
strength: 7
---
# Content

Engraving Acrylic with Diode Lasers — Abacus ChatLLM session, 2026-02-13
source: abacus | session: abacus:100885d42d | date: 2026-02-13 | messages: 22
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_2_INSTANT, OPENAI_GPT5_2, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/100885d42d.json | transcript: /home/davec/data/abacus-export/normalized/markdown/100885d42d.md
record-sha256: 4b6a201b 77dbc72b 201fe464 da94421b 3b3262ae 791093a2 2eb6433e 55e617c5 | content-sha256: fd0e2716 6a4af4f5 1e8f850e 474e7d24 5345b332 429fae15 12566528 7ea94b91
USER [2026-02-13 14:14:08]: How to engrave and cut clear cast acrylic using diode lasers. I have 24, 44, and 64 watts capable of running 12600 mm/min. Acrylic sheets are 1/8, 3/16, and 1/4 inch. First will be prototype of 1/8" using text and background eagle like shown in the image. The acrylic sheet will be mounted on walnut plywood using standoffs as a sample. Final will be half size poster using 1/4" sheet.

ASSISTANT [2026-02-13 14:14:45]: Great project 👍 — clear cast acrylic + walnut + standoffs will look sharp and professional.

Below is a **practical, diode‑specific guide** for engraving and cutting clear cast acrylic with your 24W, 44W, and 64W systems.

---

## ⚠️ First — Important Reality About Diode Lasers & Clear Acrylic

Standard blue diode lasers (≈455nm) **do not cut or engrave clear acrylic directly** because the beam passes through it.

You must use one of these methods:

### ✅ For Engraving Clear Acrylic
1. **Engrave from the back side** (mirror your design)
2. Apply one of:
   - Black tempera paint
   - Flat black spray paint
   - Black vinyl mask
   - Laser marking spray (CerMark/LaserBond)
3. Engrave through the coating — the coating absorbs the laser and etches the acrylic.

### ✅ For Cutting Clear Acrylic with Diode
You must:
- Leave protective paper on
- Or apply masking tape to both sides
- Use multiple passes
- Use strong air assist
- Elevate sheet above honeycomb

Without masking, you will struggle to cut 1/4" cleanly.

---

# 🔷 STEP 1 – Prototype (1/8" Cast Acrylic)

### Engraving Strategy (Eagle + Text)
You want:
- Frosted background eagle
- Clean readable text
- Walnut behind it

### ✅ Best Method
**Reverse engrave from the BACK side**

Why:
- Gives smooth glossy front surface
- Text looks premium
- Backlighting optional later

---

### ✅ File Setup
- Mirror entire design horizontally
- Engrave eagle as raster fill
- Engrave text as slightly deeper pass
- Leave front side untouched

---

# 🔥 Engraving Settings (Starting Points)

These are conservative and safe.

## 1/8" Cast Acrylic Engraving (Rear Engrave)

### 24W
- Speed: 3000–4000 mm/min
- Power: 80–100%
- Passes: 1–2
- Line interval: 0.08–0.12mm
- Air assist: LOW (don’t cool too much)

### 44W
- Speed: 4000–6000 mm/min
- Power: 60–80%
- Passes: 1
- Line interval: 0.08mm

### 64W
- Speed: 6000–8000 mm/min
- Power: 50–70%
- Passes: 1
- Line interval: 0.08mm

If it looks glossy instead of frosted → increase power or reduce speed.

---

# 🦅 Eagle Background Technique (Important)

You want a **light frosted fill**, not deep burning.

Use:
- Dither mode (Jarvis or Stucki)
- Lower power than text
- Slight defocus (+0.5mm) to soften texture

This gives a clean frosted glass effect.

---

# 🔥 Cutting 1/8" Clear Cast Acrylic

With masking applied to BOTH sides.

### 24W
- Speed: 300–500 mm/min
- Power: 100%
- Passes: 6–10
- Strong air assist
- Focus at surface first pass, then refocus slightly lower mid-cut

### 44W
- Speed: 500–700 mm/min
- Power: 100%
- Passes: 4–6

### 64W
- Speed: 700–900 mm/min
- Power: 100%
- Passes: 3–5

✅ Raise acrylic 10–15mm above honeycomb  
✅ Clean edge with flame polishing if needed

---

# 🔷 Mounting to Walnut (Prototype)

Best look:

- Pre-cut 4 mounting holes
- Countersink acrylic lightly (optional)
- Use 1/2" brushed aluminum standoffs
- Walnut sealed with satin polyurethane

Tip:
Drill acrylic with step bit, low speed, backer board.

---

# 🔷 FINAL VERSION (1/4" Acrylic – Half Size Poster)

Now we’re pushing diode limits.

## ✅ Engraving 1/4"
Same engraving settings as 1/8" — thickness doesn’t matter for surface engraving.

---

## 🔥 Cutting 1/4" Acrylic

This is the hard part.

### 24W
Not recommended — extremely slow.

### 44W
- Speed: 200–350 mm/min
- Power: 100%
- Passes: 10–16
- Strong air assist
- Focus midpoint of material

### 64W (Best Option)
- Speed: 350–500 mm/min
- Power: 100%
- Passes: 6–10
- Strong air assist
- Focus 1/2 depth into material

Important:
- Let material cool between passes
- Clean lens frequently
- Remove melted debris between sets

If edges flame → increase air assist or reduce speed.

---

# 🔷 Professional Look Enhancements

### ✅ Make Eagle Glow
If you edge-light with LED strip in base:
- Deepen engraving slightly
- Polish edges
- Engrave from back only

### ✅ Depth Control
Text slightly deeper than eagle
Eagle lighter frosted
Creates dimensional effect

---

# 🔷 Common Problems & Fixes

| Problem | Cause | Fix |
|----------|--------|------|
| No engraving | No masking | Paint or mask |
| Cloudy edge | Too slow | Increase speed |
| Flame marks | Low air | Increase air assist |
| Incomplete cut | Out of focus | Refocus lower |
| Melting | Too much heat | More passes, faster speed |

---

# 🔷 Safety

✅ Must confirm acrylic is **CAST**, not extruded  
✅ Never cut PVC  
✅ Ventilation required  
✅ Wear proper eye protection  

---

# 🔷 Suggested Workflow

### Prototype (1/8")
1. Mask both sides
2. Mirror artwork
3. Engrave rear
4. Cut shape
5. Drill holes
6. Mount to walnut with standoffs

### Final (1/4")
1. Engrave rear
2. Cut using 64W
3. Flame polish edges
4. Mount with 3/4" standoffs

---

If you'd like, I can:

- Help optimize engraving settings for your specific machine brand
- Help you prepare the file correctly for LightBurn
- Suggest exact power testing grid layout
- Help convert your poster image into ideal engraving format

Just tell me what software you're using.

USER [2026-02-13 14:21:23]: Yes, do all the steps you suggested, I have metric aspire and lightburn. I am not understanding why I need to reverse image, especially  for the text.

ASSISTANT [2026-02-13 14:22:01]: ### Why you “reverse/mirror” the image (especially text)

You only need to mirror **if you are engraving the back side** of the acrylic (which is the recommended way for clear cast acrylic when you want a premium front face).

Think of the acrylic like a window:

- You engrave on the **back**.
- You then **flip the sheet over** so the **front is perfectly smooth/glossy**.
- When you view it from the front, you’re looking *through* the acrylic at the engraving on the back.

If you **don’t mirror**, then after you flip the acrylic over:
- the eagle will be backward, and
- the text will read backward (like looking at writing through the back of a sign).

So:
- **Front engraving (same side you view)** → **do NOT mirror**
- **Back engraving (view from opposite side)** → **DO mirror**

That’s the whole reason. It’s not a laser requirement; it’s a “which side are you engraving vs which side are you viewing” requirement.

---

### The workflow I recommend for your poster (prototype and final)

You said “text + background eagle like shown.” The cleanest result with walnut backing is:

- **Engrave on the back**
- **View from the front**
- Optionally **paint-fill the engraving on the back** (black for contrast) or leave it frosted/white

This keeps the front face pristine and makes the piece look like a commercial award/plaque.

---

## Step-by-step in Aspire (VCarve/Aspire, metric)

#### 1) Set up job
1. New Job
2. Units: **mm**
3. Material size: your acrylic blank size (e.g., 300 × 200 mm, thickness 3.175mm for 1/8")
4. Z zero: doesn’t matter for diode, but keep consistent

#### 2) Import & create vectors
- Import the eagle graphic (preferably a clean bitmap or vector).
- Create your text as vectors in Aspire (best for crisp text).
- Lay out:
  - Big eagle as **background**
  - Text on top

#### 3) Decide what is raster vs vector in LightBurn
Best results:
- **Eagle:** raster engrave (fill)
- **Text:** raster engrave OR vector fill (LightBurn “Fill” on closed text)  
  If the text is small, raster is usually safer and cleaner.

So from Aspire, your main goal is to export:
- A **raster image** for the eagle (or keep as bitmap), and/or
- **SVG/DXF vectors** for text and outlines.

#### 4) Export
- Export **SVG** (preferred) for vectors (text, border, cut outline, holes).
- Export a **high-res PNG** for the eagle if needed:
  - 300–600 DPI equivalent (in practice: make the pixel dimensions large, don’t use tiny images)
  - grayscale (not 1-bit) if you want smooth frosted shading/dither

---

## Step-by-step in LightBurn

### A) Import and organize
1. Import SVG (text, border, cut outline, holes)
2. Import PNG eagle (if separate)
3. Layers:
   - Layer 1: Eagle raster engrave
   - Layer 2: Text engrave
   - Layer 3: Hole drilling (optional: low power “mark” or just drill manually)
   - Layer 4: Cut outline

### B) Mirror the job (for back engraving)
This is the key part you asked about.

In LightBurn:
- Use **Arrange → Mirror Horizontally** (or the mirror button)
- Mirror **everything** (eagle + text + holes + outline)

Then you place acrylic **back side up** in the machine, engrave it, and later flip it so the mirrored engraving reads correctly from the front.

**Tip:** Add a tiny non-visible “BACK SIDE” note outside the cut area (on a separate layer you don’t run) so you don’t forget the logic later.

---

## Masking / coat

… [33570 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/100885d42d.md] …

c overview (wavelength is **455 ± 5 nm**, i.e., blue):  
  [64W PRO Laser Kit with Air Assist - J Tech Photonics](https://jtechphotonics.com/?product=64w-pro-laser-kit)
- Their general guidance about clear plastics + coating to engrave (most directly relevant):  
  [Choosing the Best Laser Power for Cutting and Engraving | J Tech](https://jtechphotonics.com/?p=40443)

### How to apply that to your workflow (quick practical takeaway)
For **engraving clear cast acrylic with a 455nm diode (64W PRO)**:
- **Don’t expect direct engraving/cutting on bare clear acrylic**.
- Use one of:
  - **Black coating** (laser marking spray, flat black paint, etc.) on the side you engrave
  - Or **masking** (paper mask / tape), but be aware it can **fuse adhesive** if the process runs hot/slow.

If you want, tell me:
1) Are you engraving **from the back** (mirrored) for viewing through the front?  
2) Thickness (**1/8" or 1/4"**) and whether you’re doing **photo-style dither** or **vector fill text**  

…and I’ll suggest a tight starting range specifically for the 64W PRO (including when to use 24W/44W mode to avoid overheating).

Also note: if you reference your uploaded photos `IMG_0347.HEIC` / `IMG_0348.HEIC`, **these documents can only be used in code execution**. Text extraction can fail on large images due to size/memory limits, HEIC metadata/encoding issues, or the extraction pipeline timing out; if you want, I can provide a Python snippet to downscale/convert them to make analysis easier.
