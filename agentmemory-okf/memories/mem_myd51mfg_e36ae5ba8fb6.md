---
type: Fact
title: Restarting PrusaSlicer Print — Abacus ChatLLM session, 2026-01-31
source: abacus
description: Restarting PrusaSlicer Print — Abacus ChatLLM session, 2026-01-31
source: abacus | session: abacus:2ce8e513c | date: 2026-01-31 | messages: 18
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd51mfg_e36ae5ba8fb6
tags: ["abacus", "conversation", "chatllm", "abacus-session:2ce8e513c", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:18:58.172Z
source: agentmemory
strength: 7
---
# Content

Restarting PrusaSlicer Print — Abacus ChatLLM session, 2026-01-31
source: abacus | session: abacus:2ce8e513c | date: 2026-01-31 | messages: 18
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, CLAUDE_V4_5_SONNET, OPENAI_GPT5_1
raw: ~/data/abacus-export/raw/2ce8e513c.json | transcript: /home/davec/data/abacus-export/normalized/markdown/2ce8e513c.md
record-sha256: 101f0fd7 9bd9f426 c8fe0ba7 43257242 1a6f99c7 c889374c 319e31d0 240c0938 | content-sha256: 5f6242dc 710f630a 125c484d 66ecf9d0 3d52e44a aeb4e4a8 6b9a2960 745acc65
USER [2026-01-31 18:35:25]: In prusaslicer I have an item 250mm tall. The printer failed to detect filament was out and kept air printing. I need to restart the print at layer 83.6mm

ASSISTANT [2026-01-31 18:35:32]: To resume a print that failed at a specific height, you can use the **Cut** tool in PrusaSlicer to remove the portion that has already been printed and then generate a new G-code file for the remaining section.

#### Step 1: Cut the Model
Select your object on the platter and press the `C` key or select the **Cut** tool from the left-hand toolbar. In the settings window that appears, enter `83.6` in the **Cut height** field. Ensure that the **Keep upper part** option is selected and **Keep lower part** is deselected. Click **Perform cut** to remove the bottom section of the model.

#### Step 2: Prepare the Remaining Print
The remaining part of the model will now be sitting directly on the heatbed in the 3D view. You should check your slice preview to ensure that the first layer of this new print has enough surface area to adhere to the existing printed part. If the geometry at 83.6mm is very thin or complex, you might consider adding a brim or adjusting the cut height slightly to a more solid layer.

#### Step 3: Adjust Printer Settings
Before you start the new print, you must ensure the printer does not attempt to home the Z-axis in a way that crashes into the existing part. If your printer homes in the center of the bed, you may need to manually move the print head or modify the start G-code to home X and Y only. Additionally, ensure the bed remains heated so the original part does not lose adhesion and pop off while the new layers are being added.

#### Step 4: Glue and Alignment
Many users find it safer to print the remaining 166.4mm as a separate piece and then bond the two halves together using CA glue (super glue) or a 3D printing pen. This avoids the risk of the print head colliding with the already printed object. If you choose to print directly on top of the old part, you must be extremely precise with your Z-offset and ensure the part is perfectly aligned on the bed.

USER [2026-01-31 18:38:14]: How do I prevent it from homing, nozzle cleaning, probing, etc. I just want to bring nozzle and bed up to top and start printing at the cut layer.

ASSISTANT [2026-01-31 18:38:24]: To achieve a "seamless" resume directly on top of the existing part, you need to modify the **Start G-code** in PrusaSlicer. This is a high-risk maneuver because if the printer homes $Z$ or probes the bed, it will likely collide with your 250mm-tall object.

#### 1. Modify Start G-code
Go to **Printer Settings** > **Custom G-code** > **Start G-code**. You should copy your current code to a text file as a backup, then replace it with a "stripped" version. 

A typical "Resume" Start G-code looks like this:
```gcode
M140 S[first_layer_bed_temperature] ; Set bed temp
M104 S[first_layer_temperature]     ; Set nozzle temp
G90 ; Use absolute coordinates
G28 X Y ; Home ONLY X and Y (DO NOT HOME Z)
M190 S[first_layer_bed_temperature] ; Wait for bed temp
M109 S[first_layer_temperature]     ; Wait for nozzle temp
G1 Z100 F3000 ; Move nozzle up to a safe height (e.g., 100mm) to clear the part
```

#### 2. Critical Manual Steps
Since you are skipping $G28$ (Homing) for the $Z$ axis, the printer has no idea where the nozzle is in relation to the bed. You must "fake" the $Z$ position manually before starting the print:

1.  **Heat the printer:** Manually preheat the bed and nozzle to printing temperature.
2.  **Manually Home X and Y:** Use the printer's screen to home only $X$ and $Y$.
3.  **Set the Z-Height:** Manually move the $Z$ axis until the nozzle is just barely touching the top of the failed print (the 83.6mm mark).
4.  **Define Zero:** Send the command `G92 Z83.6` via a terminal (like OctoPrint or Pronterface) or include it at the very end of your custom Start G-code. This tells the printer: "Where you are standing right now is exactly 83.6mm."
5.  **Clear the area:** Move the nozzle up slightly ($G1 Z90$) so it doesn't drag across the part when the print starts.

#### 3. Disable the Prime Line
In your Start G-code, look for lines that look like `G1 X0 Y0 Z0.2 F1000` followed by a long $E$ movement (the purge line). **Delete or comment these out** (using a `;`). If the printer tries to go to $Z0.2$ to draw a line, it will smash into your part.

#### 4. Slicing the "Cut" Object
When you slice the object you cut at 83.6mm, PrusaSlicer will treat the bottom of that cut as $Z=0$. To fix this:
1.  Right-click the object and select **Properties**.
2.  Ensure the object is not "dropped" to the bed automatically (uncheck "Drop to bed" if prompted).
3.  Alternatively, and more safely: Slice the cut object normally (where it starts at $Z=0$ in the G-code), but use the `G92` trick above to tell the printer that the current physical height of 83.6mm is actually $Z=0$.

**Warning:** If your printer uses an inductive probe (like a Pinda or BL-Touch) for every print, it is almost impossible to run a standard "mesh bed leveling" ($G29$) with a part on the bed. You **must** disable $G29$ in your Start G-code.

USER [2026-01-31 18:39:56]: Has anyone made a script to do this?

ASSISTANT [2026-01-31 18:40:10]: Yes! There are several scripts and tools designed specifically for resuming prints at a given layer or height:

### 1. **PrusaSlicer Post-Processing Script**
PrusaSlicer has a built-in **Post-processing scripts** feature that can modify G-code after slicing. Some users have written Python scripts that:
- Strip out homing, probing, and purge lines
- Insert `G92 Z[height]` commands
- Remove all G-code below a certain Z-height

You can find these in the **Print Settings** > **Output options** > **Post-processing scripts** field.

### 2. **G-code Modifier Scripts (GitHub)**
Search GitHub for terms like:
- "resume print at layer"
- "prusa resume gcode"
- "remove gcode below height"

One popular approach is a Python script that:
- Takes your original full-height G-code
- Removes everything below Z=83.6mm
- Modifies the start G-code to skip homing/probing
- Adds `G92 Z83.6` at the beginning

### 3. **OctoPrint Plugins**
If you're using **OctoPrint**, there are plugins like:
- **Exclude Region** (can exclude layers)
- **GcodeEditor** (manual G-code tweaking)
- Some users have written custom scripts in the OctoPrint terminal

### 4. **Manual G-code Editing**
You can also manually edit the sliced G-code file:
1. Open the `.gcode` file in a text editor
2. Search for `; Z = 83.6` or the closest layer comment
3. Delete everything **above** that line (all the lower layers)
4. Replace the start G-code block with the minimal version I provided earlier
5. Add `G92 Z83.6` right after heating commands

### 5. **Prusa-Specific Tools**
Check the **Prusa forums** and **Prusa subreddit** (`r/prusa3d`). Users frequently share scripts for this exact scenario. Search for "resume print script" or "air printing recovery."

Would you like me to search for a specific ready-made script that you can use?

USER [2026-01-31 18:41:04]: yes, search pleaser

ASSISTANT [2026-01-31 18:41:33]: Yes—people have absolutely done this, and there are ready-made patterns you can copy. There isn’t a single “official” PrusaSlicer script, but the community-standard method is:

- Slice normally.
- Edit the G-code to delete everything before your resume layer.
- Replace the start of the file with a special “resume header” that:
  - heats up
  - homes X/Y only (or even skips homing)
  - sets the Z to your known height
  - then continues with the normal moves from that layer.

Below is a concrete template you can adapt for **83.6 mm**. This is adapted from Prusa forum instructions and works as a “script pattern” you paste at the top of your edited G-code, not as a PrusaSlicer field script.

### 1. Use the proven Prusa “resume header” pattern

From the Prusa forum guide on restarting prints after failure ([Prusa forum](https://forum.prusa3d.com/forum/original-prusa-i3-mk3s-mk3-print-tips-archive/instructions-to-resume-restart-a-stopped-print-e.g.-power-failure/)), here’s the header they use (I’ll adapt it to your 83.6 mm example):

```gcode
; ==== RESUME HEADER, EDITED FOR YOUR PRINT ====
M107                            ; fan off
M115 U3.0.10                    ; copy this line from your original gcode
M83                             ; extruder relative mode
G21                             ; units in mm
G90                             ; absolute coordinates

G92 Z83.6 E0                    ; TELL PRINTER: we are at Z=83.6 now
G1 Z84.1 F7200                  ; Z-hop 0.5 mm above part

G28 X Y                         ; home ONLY X and Y, NOT Z

M104 S[first_layer_temperature] ; set nozzle temp (or hardcode, e.g. 215)
M140 S[first_layer_bed_temperature]
M190 S[first_layer_bed_temperature]
M109 S[first_layer_temperature]

M83                             ; relative extrusion
M106 S255                       ; or set

… [17279 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/2ce8e513c.md] …

that use OctoPrint:

- The **web UI terminal** is just a thin wrapper around the **serial link**.
- When you use `curl` to `http://octopi/api/printer/command`, OctoPrint:
  - Receives your JSON,
  - Sends the `command` string straight over serial to the printer.

On the XL with PrusaLink:

- There is no publicly documented equivalent “pass‑through G-code” HTTP endpoint.
- The firmware can *technically* do the same thing internally (it clearly sends G-code to the motion planner), but Prusa hasn’t exposed that in the web API yet. The open GitHub issue asking for exactly this is still unresolved: [Direct G-Code entry for PrusaLink](https://github.com/prusa3d/Prusa-Link/issues/832).

### What this means for your use case

If you want the **OctoPrint-style ability to type `G92 Z...` from your desk**:

You need **something that talks serial G-code directly**:

1. **Run OctoPrint (or Klipper/Fluidd/Mainsail) on a Pi**, plug the XL into USB:
   - You then get a full terminal.
   - You can send `G28 X Y`, `G92 Z102.48`, etc. exactly like you’re used to.
2. Or:
   - Use the printer’s front panel + tiny helper G-code files, as described before.

Until Prusa exposes a “send raw G-code” endpoint in PrusaLink/Connect, the XL’s LAN interface just isn’t equivalent to what OctoPrint gives you.

If you tell me whether you’re willing to drop a Pi on the XL, I can outline a very minimal OctoPrint setup purely for “terminal + job start” so you can keep using PrusaLink/Connect for everything else.
