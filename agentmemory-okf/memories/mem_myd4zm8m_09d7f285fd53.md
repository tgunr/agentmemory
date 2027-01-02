---
type: Fact
title: Using Vivosun AeroZesh S — Abacus ChatLLM session, 2026-01-25
source: abacus | s
description: Using Vivosun AeroZesh S — Abacus ChatLLM session, 2026-01-25
source: abacus | session: abacus:1613dce009 | date: 2026-01-25 | messages: 26
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project:
resource: agentmemory://memory/mem_myd4zm8m_09d7f285fd53
tags: ["abacus", "conversation", "chatllm", "abacus-session:1613dce009", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:17:25.107Z
source: agentmemory
strength: 7
---
# Content

Using Vivosun AeroZesh S — Abacus ChatLLM session, 2026-01-25
source: abacus | session: abacus:1613dce009 | date: 2026-01-25 | messages: 26
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, OPENAI_GPT5_2, OPENAI_GPT5_2_INSTANT, CLAUDE_V4_5_SONNET, CLAUDE_V4_5_HAIKU, CLAUDE_V4_5_SONNET_THINKING
raw: ~/data/abacus-export/raw/1613dce009.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1613dce009.md
record-sha256: 857b439e bcb86900 18983e33 3ffd701f e846bcfe 60978330 35217f69 df9eee6c | content-sha256: a26d46cf a628eca0 f1344467 6264630d 5f3100ac 564b47e3 c2358e94 89b7879e
USER [2026-01-25 19:07:45]: How to use a Vivosun AeroZesh S as a smoke filter for a CNC laser?

ASSISTANT [2026-01-25 19:08:12]: Using a Vivosun AeroZesh S (typically the S4 or S6) as a smoke filter for a CNC laser is a common and effective DIY solution for managing fumes and odors. While originally designed for grow tents, its high CFM (Cubic Feet per Minute) and compatibility with activated carbon filters make it ideal for laser exhaust systems.

### 1. Required Components
To set this up effectively, you will need:
*   **AeroZesh S Inline Fan:** The "S" series is the standard smart fan.
*   **Activated Carbon Filter:** This is essential for scrubbing the chemical odors and VOCs (Volatile Organic Compounds) produced by laser cutting.
*   **Flexible Ducting:** Usually 4-inch or 6-inch, depending on your fan model.
*   **Duct Clamps:** To ensure airtight seals.
*   **Laser Enclosure:** Your CNC laser must be in an enclosure to capture the smoke before it can be filtered.

### 2. Configuration Options
There are two primary ways to orient the system:

#### Option A: Pull Configuration (Recommended)
In this setup, the fan pulls air through the filter. This is generally more efficient for odor control.
1.  **Laser Enclosure** → **Ducting** → **AeroZesh Fan** → **Carbon Filter**.
2.  The fan "pushes" the dirty air into the filter.
3.  **Benefit:** This allows you to vent the scrubbed air directly back into the room if you cannot vent outside.

#### Option B: Push Configuration (Exhausting Outside)
If you are venting to a window, use the filter as a "pre-filter" to keep the fan clean.
1.  **Carbon Filter** → **AeroZesh Fan** → **Ducting** → **Window/Outside**.
2.  The fan pulls air through the filter first, then pushes it out the vent.
3.  **Benefit:** Protects the fan motor from heavy soot and debris buildup.

### 3. Installation Steps
*   **Seal the Enclosure:** Ensure your CNC laser enclosure is as airtight as possible, leaving only a small intake vent on the opposite side of the exhaust port to create a "cross-flow" of air.
*   **Connect the Ducting:** Use the [Vivosun Duct Clamps](https://vivosun.com/vivosun-aerozesh-fan-air-filtration-kit-carbon-filter-ducting-p137517152318377993) to attach the ducting to the laser's exhaust port and the AeroZesh intake.
*   **Mount the Fan:** The AeroZesh S comes with a mounting plate. It is best to mount it to a wall or the side of your workbench to reduce vibration.
*   **Install the Filter:** Attach the carbon filter to the exhaust side of the fan. Ensure the "pre-filter" (the white cloth sleeve) is on the outside of the carbon filter to catch large dust particles.

### 4. Operation and Maintenance
*   **Fan Speed:** Use the [E12 or GrowHub controller](https://vivosun.com/vivosun-smart-grow-system-aerozesh-4-inch-kit-p144033807150777094-v145729559024154611) to set the fan to a high speed during cutting. Laser smoke is much denser than grow tent air, so you will likely need to run it at 80-100% power.
*   **Filter Life:** Laser cutting (especially wood and acrylic) will clog a carbon filter much faster than plants will. If you start to smell "burnt" odors in the room, it is time to replace the carbon canister.
*   **Safety Note:** A carbon filter alone does not remove 100% of toxic sub-micron particulates. If you are cutting materials like PVC (which you should never do) or high volumes of MDF, it is highly recommended to vent the exhaust outside even after it passes through the filter.

For more detailed assembly diagrams, you can refer to the [Vivosun AeroZesh User Manual](https://image.next.vivosun.com/file-asset/file/0c331a41c0f4e107d8028b76af069c08.pdf).

USER [2026-01-25 19:11:03]: this assumes I have an enclosure for the CNC which I don't, I only have a shroud for the laser connected to a 4" hose.

ASSISTANT [2026-01-25 19:11:21]: You can still use the AeroZesh S + carbon filter with just the laser head shroud, but you have to treat it like a **“source capture”** system (like a fume arm), not like full-machine extraction. The two big constraints are: (1) you’ll need **more airflow** than you think because the capture area is small and leaky, and (2) without an enclosure you’ll never get 100% capture.

### How to hook it up (works with your 4" hose)

#### Recommended layout (filter first, then fan)
This keeps the fan cleaner and reduces tar buildup on the blades.

**Laser shroud (4") → carbon filter → AeroZesh S (4") → optional extra duct → exhaust**

- Put the **carbon filter as close as practical to the laser** (shorter duct = less loss).
- Use clamps/tape so you’re not sucking room air through leaks in the duct instead of through the shroud.

If you are **not exhausting outside** and you’re relying on the carbon filter to “clean” the air and dump it back into the room, understand:
- carbon helps with **odor/VOCs**, but it’s not a true HEPA smoke solution for fine particulates.
- you’ll still get a haze/smell with acrylic/plywood unless capture is excellent.

#### Alternate layout (fan first, then filter)
**Laser shroud → AeroZesh → carbon filter → room**

This can work too. Some people prefer it because the fan “pulls harder” at the shroud in practice, but it also tends to load the fan with sticky smoke.

### Setup tips that matter a lot without an enclosure

#### 1) Maximize capture at the shroud
- Keep the shroud **as low/close to the cut as safely possible**.
- If your shroud has gaps, add a **silicone skirt / brush ring / magnetic vinyl curtain** around the bottom edge to reduce blow-by while still letting it glide over the work.
- Make sure your **air-assist** isn’t blasting smoke sideways out of the capture zone. (You want airflow to go *into* the shroud, not out into the room.)

#### 2) Minimize static pressure losses
Inline fans lose real airflow fast with restriction.
- Keep the 4" run **short and straight**.
- Avoid tight bends; use **gentle sweeps**.
- Don’t neck down to smaller fittings.
- Seal all joints (foil HVAC tape works better than duct tape).

#### 3) Provide make-up air (counterintuitive but important)
If the shroud is very “closed” and the fan is strong, you can end up starving the inlet and reducing effective capture.
- Make sure the shroud has a clear path for air to enter around the cut area.

### What to expect (realistic)
- On **wood/paper/leather**: you can get “pretty good” smoke reduction if the shroud fits well and airflow is high.
- On **acrylic**: odor is harder; carbon helps but you may still smell it.
- On anything you shouldn’t laser (PVC/vinyl, etc.): don’t attempt—filtration doesn’t make that safe.

### If you tell me 3 details, I’ll recommend a specific configuration
1) Which AeroZesh S model do you have (`S4` 4" or `S6` 6")?  
2) Are you trying to **recirculate** filtered air into the room, or can you **vent out a window**?  
3) What materials are you mostly cutting (plywood/MDF/acrylic/etc.)?

With those, I can suggest: fan placement, whether to keep it all 4", and whether you need a simple add-on like a prefilter box or spark screen ahead of the carbon.

USER [2026-01-25 19:15:03]: s4  the problem is the filter only has a 4" Intake. so if connected to hose to shroud the pre filter sock is useless

ASSISTANT [2026-01-25 19:15:14]: You are exactly right. When you connect a hose directly to the 4" flange of a carbon filter, you are using it in **"Inline Mode."** In this setup, the smoke goes straight into the carbon bed, and the white pre-filter "sock" on the outside does nothing because the air is moving from the *inside out*.

This is a major problem for CNC lasers because laser smoke is "sticky" (full of tars and resins). Without a pre-filter, the carbon pores will clog with physical soot in a matter of days, rendering the expensive filter useless for odors.

Here are the two best ways to solve this for an AeroZesh S4 setup:

### Option 1: The "Filter Box" (Best for Filter Life)
Since you don't have a CNC enclosure, you can build or buy a small, airtight plastic tote to act as a "mini-enclosure" for the filter itself.
1.  **The Box:** Get a plastic storage bin with a gasket lid.
2.  **Input:** Cut a 4" hole in one side and install a 4" bulkhead/flange. Connect your **shroud hose** here.
3.  **The Filter:** Place the Carbon Filter (with the white sock ON) inside the box.
4.  **The Fan:** Mount the AeroZesh S4 to the *other* side of the box, or connect it via a short piece of ducting to the filter's 4" flange.
5.  **How it works:** The fan pulls air out of the filter. This creates a vacuum inside the box. The smoke from your shroud is sucked into the box, passes through the **white sock** (catching the soot), then through the carbon (catching the smell), and finally out through the fan.

### Option 2: The "Inline Pre-Filter" (Easiest Setup)
If you don't want to build a box, you need to add a sacrificial filter *before* the carbon filter to catch the "gunk."
1.  **Setup:** Shroud → Hose → **Inline HEPA or Dust Filter** → AeroZesh Fan → Carbon Fil

… [23976 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/1613dce009.md] …

enter inlet design

### 3. **Adjusted dimensions** ✅
   - Removed unnecessary parameters:
     - `inlet_offset_x` (no longer needed, inlet is centered)
     - `inlet_height_from_bottom` (inlet is on bottom)
     - `diffuser_angle` and `diffuser_depth` (natural rise provides dispersion)

## How It Works Now:
- **Smoke enters** → Bottom center through 4" hole
- **Rises naturally** → Fills chamber from below
- **Spreads radially** → Filter sits directly above, captures evenly from all sides
- **Draws upward** → Fan pulls through filter and exhausts

This is a much cleaner, more effective design. The natural buoyancy of hot laser smoke + centered airflow = perfect even distribution without complex baffles!

Here is the edited code:

USER [2026-01-27 00:00:57]: You have the inlet_port in wrong orientation, its not inline with the hole

ASSISTANT [2026-01-27 00:01:10]: I have corrected the orientation of the `inlet_port` in the `assembly_preview` module.

Previously, while the hole in the box was correctly moved to the bottom center, the preview of the 3D-printable spigot was still being rendered on the side wall using outdated offset parameters. I have updated the `assembly_preview` to translate the `inlet_port` to the bottom center (`outer_width / 2`, `outer_depth / 2`) and rotated it 180 degrees so it points downward, perfectly aligning with the intake hole.

The model now correctly reflects the "bottom-in, top-out" vertical airflow design we discussed.

Here is the edited code:
