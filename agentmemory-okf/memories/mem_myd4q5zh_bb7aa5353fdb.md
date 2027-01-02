---
type: Fact
title: Airweights Vacuum Table Material — Abacus ChatLLM session, 2025-09-29
source: ab
description: Airweights Vacuum Table Material — Abacus ChatLLM session, 2025-09-29
source: abacus | session: abacus:12d73a7741 | date: 2025-09-29 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_
resource: agentmemory://memory/mem_myd4q5zh_bb7aa5353fdb
tags: ["abacus", "conversation", "chatllm", "abacus-session:12d73a7741", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:10:03.846Z
source: agentmemory
strength: 7
---
# Content

Airweights Vacuum Table Material — Abacus ChatLLM session, 2025-09-29
source: abacus | session: abacus:12d73a7741 | date: 2025-09-29 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_LOW, XAI_GROK_4_FAST, OPENAI_GPT5_CHAT
raw: ~/data/abacus-export/raw/12d73a7741.json | transcript: /home/davec/data/abacus-export/normalized/markdown/12d73a7741.md
record-sha256: 6a2490b2 18ff50ff 941fff2a 29116cf7 c5c08730 f7d997c1 0b8c9be4 0d990b5d | content-sha256: 08cb77b3 2604bad4 90b6cd3b c88fe8de 76e3ede0 4d1ce506 3ead5fb4 e635ed1c
USER [2025-09-29 18:54:46]: What material is the airweights vacuum table made from?

ASSISTANT [2025-09-29 18:55:44]: Short answer: AirWeights doesn’t explicitly state the table material on their product pages. From the design and photos, it appears to be a machined aluminum vacuum table with an integrated manifold.

If you need the exact alloy/finish, I recommend asking them directly via their Contact page:
- AirWeights Table pages: 24x24 and 24x48 (no material listed) [24x24](https://airweights.com/products/airweights-table-24x24), [24x48](https://airweights.com/products/airweights-table-24x48)
- Contact AirWeights: [airweights.com/pages/contact](https://airweights.com/pages/contact)

USER [2025-09-29 18:57:53]: What would be a good material to use?

ASSISTANT [2025-09-29 18:58:48]: ### Recommended Materials for Vacuum Tables

For a vacuum table like the AirWeights system—used in CNC machining for workholding— the choice of material is crucial for balancing strength, machinability, vacuum integrity, and cost. Based on common industry practices for similar vacuum workholding tables (e.g., those used for holding flat stock like wood, composites, or metals during routing or milling), aluminum is widely regarded as the best overall material. Here's why, along with alternatives:

#### Why Aluminum?
- **Strength and Rigidity**: Aluminum alloys (such as 6061 or 7075) provide excellent stiffness-to-weight ratio, ensuring the table remains flat and resists deformation under vacuum pressure or machining loads. It's lightweight, which makes it easier to handle and integrate into CNC setups.
- **Machinability**: It machines cleanly for creating the grid of vacuum channels, ports, and mounting holes without excessive tool wear. Anodizing (a common finish) adds corrosion resistance and seals the surface to prevent leaks.
- **Thermal Properties**: Low thermal expansion helps maintain precision during operations where heat from cutting tools is involved.
- **Cost-Effectiveness**: More affordable than alternatives like stainless steel, while still durable for most shop environments. It's non-magnetic, which is a plus if you're working with magnetic-sensitive materials.
- **Vacuum Performance**: Aluminum's smooth surface finish supports good sealing with gaskets or pods, and it's easy to integrate manifolds for even vacuum distribution.

Many commercial vacuum tables, including those similar to AirWeights, use anodized aluminum for these reasons. If you're building or customizing one, start with 6061-T6 aluminum plate (about 1/2" to 1" thick) for a 24x24" table—it's readily available and CNC-friendly.

#### Alternatives to Consider
- **Stainless Steel (e.g., 304 or 316)**: Opt for this if corrosion resistance is critical (e.g., in humid or chemical-exposed environments). It's stronger and more durable than aluminum but heavier, more expensive, and harder to machine, which could increase fabrication costs. Good for high-vacuum applications but overkill for standard CNC workholding.
- **Acrylic or Polycarbonate (for Low-Load Applications)**: These plastics are transparent (helpful for visibility), lightweight, and cheap, but they're not suitable for heavy-duty CNC due to lower rigidity and potential warping under vacuum or heat. Best for prototyping or light-duty laser cutting.
- **Composite Materials (e.g., Phenolic Resin or MDF with Epoxy Coating)**: Used in budget or woodworking-specific tables. They're flat and affordable but absorb moisture, leading to warping, and lack the precision of metals for metalworking.

#### Key Factors for Your Choice
- **Application**: For general CNC (wood, plastic, light metals), aluminum is ideal. For heavy industrial use or harsh conditions, lean toward stainless.
- **Budget and Fabrication**: Aluminum is easiest for DIY or small shops; expect $200–500 for raw stock for a 24x24" table.
- **Finishing**: Always anodize or powder-coat to enhance durability and vacuum sealing.
- **Sourcing**: Check suppliers like McMaster-Carr or OnlineMetals for pre-machined plates.

If you're designing a custom table inspired by AirWeights, I recommend prototyping with aluminum and testing vacuum hold-down on your specific materials. If you provide more details about your CNC setup or intended use (e.g., materials being held, machine size), I can refine this further!

USER [2025-09-29 19:01:39]: Can MDF with epoxy be made?

ASSISTANT [2025-09-29 19:01:51]: Yes — **MDF with epoxy** can definitely be made into a vacuum table, and in fact, that’s a common DIY or low-cost alternative to an aluminum system. Let me break it down:  

---

### ✅ How MDF with Epoxy Works
- **MDF Base**: Medium Density Fiberboard is cheap, readily available, and already very flat (important for vacuum sealing).  
- **Epoxy Sealing**: Raw MDF is porous, so you must seal it fully with epoxy resin (or a similar sealer like polyurethane) to:
  - Prevent vacuum leaks through the wood fibers.
  - Protect against swelling/warping from humidity.
  - Increase surface hardness so it doesn’t dent or wear out quickly.  

People often do **multiple coats of thin epoxy**, sanding in between, to fully fill pores and create a glassy smooth surface.

---

### ⚒️ Construction Steps (simplified)
1. **Cut MDF panel** to desired size (e.g., 24x24").  
2. **Route channels** (grooves) for vacuum distribution, forming a grid pattern.  
3. **Drill vacuum ports** (holes) that connect to a manifold or vacuum fitting.  
4. **Seal with epoxy** (several thin coats recommended, applied with brush/roller or flood coat).  
   - Make sure epoxy goes into all routed channels and drilled holes.  
5. **Add gasket material** (foam cord or rubber) in the routed grooves to define a vacuum zone.  
6. Optionally, mount the MDF/epoxy table to an aluminum or plywood backing for stiffness.

---

### 🔑 Pros
- **Ultra-low-cost** compared to aluminum or phenolic resin tables.  
- **Easy to fabricate** with woodworking tools.  
- **Lightweight** but still strong enough for wood or plastic machining.  

### ⚠️ Cons
- **Durability**: MDF wears faster than aluminum if you cut into it accidentally.  
- **Vacuum Loss Risk**: If epoxy coating is thin or chipped, leaks will happen.  
- **Flatness**: Good enough for woodwork, but won’t stay as true as aluminum for precision metal machining.  

---

### 🧠 When It’s a Good Choice
- CNC woodworking, sign-making, plastics → ✅  
- Occasional/light-duty projects → ✅  
- Precision metal machining → ❌ (use aluminum or steel instead).  

---

👉 So yes, MDF with epoxy *can absolutely* be made into a vacuum table. It’s a popular DIY route!  

Do you want me to sketch out (or even CAD-style illustrate) a **basic MDF-epoxy vacuum table design** showing the grooves, ports, and seal layout? That way you’d have a visual blueprint to build from.

USER [2025-09-29 19:05:32]: yes

ASSISTANT [2025-09-29 19:05:42]: Perfect 👍 Let’s lay out a **basic MDF + epoxy vacuum table design** concept. I’ll describe the geometry clearly, then I can generate you a diagram view (like a CAD-style sketch).  

---

### 📐 MDF + Epoxy Vacuum Table Layout (24x24 example)
#### 1. **Layers**
- **Top Layer (MDF, sealed with epoxy)**  
  - Routed **grid of channels** about ½" apart, ~⅛–¼" deep.  
  - A **foam cord gasket** goes into the channel to define the vacuum area.  
  - Smooth sealed surface holds the workpiece.  

- **Port Layer (MDF or backer plate)**  
  - Holes drilled through to connect channels to a central **vacuum port fitting**.  
  - The backside can be sealed too (with epoxy or polyurethane).

#### 2. **Vacuum Grid Channel Pattern**
- Typical spacing: **1–2 inches** between grooves.  
- Channels form a crosshatch grid.  
- At intersections, deeper holes connect to vacuum plenum or port.

#### 3. **Vacuum Port**
- 1 or more **NPT/barbed fittings** drilled through the side or bottom.  
- Connects to shop vac or a proper vacuum pump.  

---

### 📊 Dimensions Example
- Table Size: 24" × 24" × ¾" MDF.  
- Channel Width/Depth: ¼" wide × ⅛" deep.  
- Gasket: ⅛" diameter round foam cord pressed into channels.  
- Coating: 2–3 layers of thin epoxy resin, then sand smooth.  

---

If you like, I can generate a **top-down sketch** showing:  
- Grid pattern of channels  
- Gasket lines  
- Vacuum ports  

➡️ Do you want it more like a **schematic diagram** (black & white, blueprint-style), or a **3D illustration** (render-like, showing depth and epoxy coating)?

USER [2025-09-29 19:09:15]: Do both

ASSISTANT [2025-09-29 19:10:26]: [image · Seedream 4.0 · prompt: Black-and-white, clean schematic/blueprint-style top-down diagram on neutral white background, no color fill; crisp vector lines. Show a 24" x 24" square MDF vacuum table top view with a precise dimension line noting 24" x 24". Inside, a square grid of routed vacuum channels: 0.25" wide, 0.125" deep] https://cdn.abacus.ai/images/692b0f56-2c08-420b-98c0-9a48e51e710f.png

[image · Seedream 4.0 · prompt: 3D isometric render of a 24" x 24" x 3/4" MDF vacuum table on a clean neutral gray seamless background, studio softbox lighting. Top surface shows routed vacuum channels forming a precise grid at ~1.5" spacing, channels ~0.25" wide and ~1/8" deep. A glossy, transparent epoxy seal uniformly coats the] https://cdn.abacus.ai/images/36cb0262-1458-4827-9413-ec7c87284e6e.png

I created both:
- A black-and-white schematic/blueprint top view with section detail
- A 3D isometric render showing construction, epoxy, channels, gasket, and port

Would you like any changes? For example:
- Different table size or channel spacing
- Alternate gasket routing (zones, perimeter-only, checkerboard)
- Bottom-exit port and manifold vs side port
- Add bolt patterns or T-slots for mounting
- Dimensioned drill/tap spec for the vacuum fitting
- BOM and step-by-step build notes
