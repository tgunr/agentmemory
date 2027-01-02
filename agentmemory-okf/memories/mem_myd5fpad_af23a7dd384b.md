---
type: Fact
title: Removing Fuzzies from CNC Plaque — Abacus ChatLLM session, 2026-05-06
source: ab
description: Removing Fuzzies from CNC Plaque — Abacus ChatLLM session, 2026-05-06
source: abacus | session: abacus:a3749095d | date: 2026-05-06 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_p
resource: agentmemory://memory/mem_myd5fpad_af23a7dd384b
tags: ["abacus", "conversation", "chatllm", "abacus-session:a3749095d", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:29:56.149Z
source: agentmemory
strength: 7
---
# Content

Removing Fuzzies from CNC Plaque — Abacus ChatLLM session, 2026-05-06
source: abacus | session: abacus:a3749095d | date: 2026-05-06 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_3_INSTANT, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/a3749095d.json | transcript: /home/davec/data/abacus-export/normalized/markdown/a3749095d.md
record-sha256: ad147826 02c737f4 58168ca6 abb8603e 689d8a30 3e4228d7 220b89bc a7c5f2d9 | content-sha256: 4e64cc9f 55131e11 6544d264 970c01e7 f635f637 ff6bb2a1 dc39c2e2 e55018c8
USER [2026-05-06 21:09:20]: In this red plaque that I made using a 100 CNC with a 30° be bad there’s tiny little fuzzies inside some of the letters. I’ve tried using a metal brush and compressed air, but they still remain in some of the letters. What are some better ways to remove these little fuzzies?

ASSISTANT [2026-05-06 21:09:31]: Ah yeah, those little “fuzzies” are super common with V-carving—especially in softer woods or MDF. They’re basically torn fibers that didn’t fully shear cleanly.

A metal brush + air usually isn’t enough because the fibers are still attached. Here are some better ways to deal with them:

### 🔧 Best cleanup methods

**1. Light sanding (most reliable)**
- Use **fine sandpaper (220–400 grit)**  
- Wrap it around something flat (or even your finger) and lightly go over the surface  
- For inside letters, try:
  - folded sandpaper
  - sanding sticks (like for model kits)
- This actually cuts the fibers instead of just bending them

**2. Stiff nylon brush (better than metal here)**
- A **stiff nylon or brass brush** works better than steel sometimes  
- Use it with a bit of pressure in different directions

**3. Seal + sand trick (very effective)**
- Lightly apply:
  - sanding sealer, or
  - diluted wood glue, or
  - clear coat (spray works well)
- Let it dry, then sand lightly  
👉 This stiffens the fuzz so it snaps off clean

**4. Heat method (quick hack)**
- Carefully pass a **heat gun or small torch** quickly over the surface  
- It burns off the tiny fibers  
⚠️ Go very light—too much heat will scorch your plaque

**5. Dental picks / hobby tools**
- For stubborn spots inside letters  
- Tedious, but great for detailed work

---

### ⚙️ For next time (to prevent fuzzies)

- Use a **sharper V-bit** (huge difference)
- Reduce feed rate slightly
- Increase spindle speed
- Take a very light **final finishing pass**
- Use **downcut or compression bits** (if applicable)
- Pre-seal wood before carving (especially MDF)

---

If you want, tell me what material you used (MDF, pine, hardwood, etc.) and your CNC settings—I can help you dial it in so you get cleaner cuts next time 👍

USER [2026-05-06 21:11:12]: This is red Oak and I’m using 300 in./min. at spindle speed of 16,000

ASSISTANT [2026-05-06 21:11:23]: Red oak is notoriously "stringy" because of its large open pores and tough grain, which explains why those fibers are putting up a fight.

At **300 in/min** with a **16,000 RPM** spindle speed, your chip load is likely a bit high for a 30° V-bit in red oak. Even though red oak is a hardwood, it tends to "splinter" or "tear" rather than shear cleanly if the bit is moving too fast for the RPM.

#### Why the fuzzies are staying put
Red oak fibers are very strong. When you use a metal brush or air, you're mostly just moving the "hinge" of the fiber back and forth rather than snapping it off.

#### Better removal techniques for Red Oak:
*   **The "Seal and Snap" (Highly Recommended):** Spray a light coat of shellac or sanding sealer into the letters. This makes those fuzzy fibers brittle. Once dry, a quick pass with a stiff nylon brush or fine sandpaper (220 grit) will cause the stiffened fibers to snap off cleanly rather than just bending.
*   **Flame Singeing:** Use a butane torch (like a kitchen torch) and pass it very quickly over the carving. The tiny fuzzies have a high surface area and will incinerate almost instantly while the bulk wood remains unscorched. Just be ready to brush away the carbon dust.
*   **Detail Sanding Sticks:** Since it's a 30° V-groove, you can glue a small piece of 220 grit sandpaper to a thin wedge of wood or a popsicle stick to get right into the "V" and shear the fibers.

#### Adjustments for your next run:
To get a cleaner cut directly off the machine in red oak, try these tweaks:

*   **Reduce Feed Rate:** Drop your speed to about **150–200 in/min** while keeping the RPM at **16,000**. This gives the bit more "bites" per inch, allowing it to shear the grain more effectively.
*   **Multiple Passes:** If you aren't already, do a "roughing" pass leaving about 0.01" or 0.02" of material, followed by a high-speed "finishing" or "cleaning" pass at the full depth.
*   **Pre-Finish with Shellac:** Apply a coat of shellac to the surface of the wood before you start the CNC. It stabilizes the top fibers and prevents them from lifting as much during the carve.
*   **Check Bit Sharpness:** 30° bits have very fragile tips. If you've hit a knot or a screw, or even just through a lot of oak, the very tip might be microscopicly dull, causing it to push fibers rather than cut them.

USER [2026-05-06 21:12:03]: That are on the inside of the letters, not on the outside

ASSISTANT [2026-05-06 21:12:11]: Since the fuzzies are trapped **inside** the deep "V" grooves of the letters, standard surface sanding won't reach them, and air isn't strong enough to break the "hinge" of the red oak fibers.

Here are the most effective ways to clear the inside of those channels:

#### 1. The "Brittle Break" Method (Most Effective)
Red oak fibers are flexible and tough, which is why they just bend when you brush them. You need to make them fragile so they snap off.
*   **Apply Sealer:** Use a small brush to paint a bit of **Sanding Sealer** or **Dewaxed Shellac** (like Zinsser Bulls Eye) directly into the letters.
*   **Dry and Brush:** Once it’s bone dry (usually 15-20 mins), the fuzzies will be stiff and "plasticized."
*   **Nylon/Brass Brush:** Use your brush now. Instead of bending, the fibers will snap off like tiny glass shards because the sealer has bonded them into a rigid shape.

#### 2. The Butane Singe (Fastest)
This is a favorite for CNC hobbyists dealing with stringy hardwoods.
*   Use a **butane torch** (a culinary torch or even a long-neck lighter).
*   Pass the flame quickly over the open letters. Because the fuzzies have almost zero mass but high surface area, they will vaporize instantly before the actual walls of the letters have time to scorch.
*   Follow up with a dry toothbrush to whisk away the tiny bit of carbon dust left behind.

#### 3. Modified Sanding Tools
Since a standard sheet of sandpaper won't fit well into a 30° groove:
*   **Sandpaper "Files":** Fold a piece of 220-grit sandpaper in half so it has grit on both sides and create a sharp crease. Use that crease as a "file" to slide through the V-channel.
*   **Sanding Sticks:** Glue a small strip of sandpaper to a **popsicle stick** that you have carved into a point, or use a **tapered dental pick** wrapped in a tiny piece of sandpaper.

#### 4. Brass Wire Wheel (Low RPM)
If you have a Dremel or rotary tool:
*   Use a **small brass wire wheel** on a very low speed setting. 
*   Lightly "tickle" the inside of the letters. Brass is softer than steel, so it is less likely to chew up the wood, but it has enough "bite" to grab those stubborn fibers inside the groove and rip them out.

#### Pro Tip for your next carve:
If you find you are getting a lot of internal fuzzies, try a **"Spring Pass"**. Once the CNC finishes the carve, run the exact same toolpath a second time without changing anything. The bit won't be under "load" from removing bulk material, so it will simply clean up any fibers that deflected away from the bit during the first pass.

USER [2026-05-06 21:16:51]: Would using white oak be better?

ASSISTANT [2026-05-06 21:16:59]: In short: **Technically no, White Oak will likely be even more "fuzzy" and difficult than Red Oak.**

While they look similar, their cellular structure is different, and White Oak is generally considered the more difficult of the two for CNC detail work. 

### Why White Oak is harder to carve:
*   **Tyloses:** White Oak has its pores "plugged" with a biological material called tyloses (which is why it’s used for whiskey barrels—it's waterproof). This makes the wood much denser and harder on your bits.
*   **Grain Strength:** The fibers in White Oak are even tougher and more prone to "stringing" than Red Oak. When a V-bit hits a vein of White Oak, it tends to tear the fiber out of the pore rather than cutting it cleanly, leading to even bigger "fuzzies" inside your letters.
*   **Chipping:** Because it is more brittle, you also run a higher risk of the sharp corners of your letters (like the top of an 'A') "chipping" or "tearing" away entirely.

---

### What wood WOULD be better for clean CNC carves?
If your goal is to have zero fuzzies inside the letters straight off the machine, you want **"closed-grain" hardwoods**. These have a tight, uniform structure that shears like butter.

**The "Top Tier" for CNC Carving:**
1.  **Hard Maple:** This is the gold standard. It is very dense and cuts exceptionally clean. Letters usually come out looking polished.
2.  **Cherry:** Very smooth grain. It’s slightly softer than Maple but carves beautifully with almost zero fuzz.
3.  **Walnut:** Excellent for V-carving. It is expensive, but it holds detail incredibly well.
4.  **Beech:** Often overlooked, but it is

… [1081 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/a3749095d.md] …

ht, neutral “white oak” look** but want cleaner CNC cuts, you’ve got some really good options:

### 👍 Best light-colored alternatives

**1. Hard Maple (top recommendation)**
- Color: very light cream / almost white  
- Grain: tight, smooth, almost no pores  
- CNC result: **super crisp, almost zero fuzzies**
- Downside: harder wood → needs sharp bits and slightly slower feeds

**2. Soft Maple**
- Color: still light, slightly warmer than hard maple  
- Grain: still tight  
- CNC: very clean, easier to cut than hard maple  
- Good balance of looks + machinability

**3. Birch (especially Baltic birch or solid birch)**
- Color: pale, slightly yellow tone  
- Grain: fine and uniform  
- CNC: **very clean cuts**, minimal fuzz  
- Often cheaper than maple

**4. Poplar**
- Color: light but can have green/purple streaks  
- Grain: soft and even  
- CNC: cuts clean but is softer → edges not as sharp as maple  
- Great if you're painting, less ideal if you want a natural finish

---

### ⚠️ Woods to avoid (for your issue)
- **White Oak / Red Oak** → open grain = fuzz city  
- **Ash** → looks similar to oak, same problem  
- **Pine** → soft + stringy grain = even worse fuzzing

---

### Quick takeaway
If you want:
- **Closest look to white oak but WAY cleaner cuts → Hard Maple**
- **Easier machining but still clean → Soft Maple or Birch**

---

If you want, I can also suggest **exact feed/speed settings for maple with your 30° bit** so you get super crisp lettering right off the machine.
