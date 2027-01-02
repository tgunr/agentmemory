---
type: Fact
title: Starting Print at Layer — Abacus ChatLLM session, 2025-10-07
source: abacus | se
description: Starting Print at Layer — Abacus ChatLLM session, 2025-10-07
source: abacus | session: abacus:d90b02d4b | date: 2025-10-07 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: ch
resource: agentmemory://memory/mem_myd4r7dc_e70e296713dd
tags: ["abacus", "conversation", "chatllm", "abacus-session:d90b02d4b", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:10:53.467Z
source: agentmemory
strength: 7
---
# Content

Starting Print at Layer — Abacus ChatLLM session, 2025-10-07
source: abacus | session: abacus:d90b02d4b | date: 2025-10-07 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_MINIMAL
raw: ~/data/abacus-export/raw/d90b02d4b.json | transcript: /home/davec/data/abacus-export/normalized/markdown/d90b02d4b.md
record-sha256: 0ba34de6 8bbe39c0 af13eeb8 37780e56 cd28039e 928ce1c0 440cdf0d 7db790bf | content-sha256: 7307c1d0 d58fc422 8a42b2b9 714ff16b f29fb78e 8fef0604 3ff5cc5d e4243abf
USER [2025-10-07 10:20:14]: In Prusa Slicer, how do I start a print at a certain layer or Z value?

ASSISTANT [2025-10-07 10:20:32]: To resume/insert a print starting at a specific layer or Z height in PrusaSlicer, you have a few good options. Pick the one that fits your goal.

1) Use “Cut” to split the model and print only the upper part
- In the 3D view, select the model.
- Press C (or right‑click → Cut).
- Choose “Cut” and move the plane to the Z you want to start at (you can type an exact value).
- Keep the upper part only (delete or hide the lower part).
- Slice and print just that upper section.
Tip: This is ideal for reprinting top layers or starting from a known Z without modifying G-code.

2) Use “Layer range” modifiers to change settings above a Z
- Slice the model.
- In the Preview, note the Z height of the layer you want.
- Right‑click the model → Add modifier → Height range modifier.
- Set the From/To heights and apply different settings (e.g., infill, speeds, supports) only above that Z.
Note: This doesn’t skip printing lower layers; it changes settings starting at a Z.

3) Start a print at a Z by editing G-code (advanced/resume scenarios)
If you’ve already printed the lower part (e.g., a failed print stopped halfway) and want to restart from a Z:
- Determine the restart height:
  - In Preview, find the exact Z of the last completed layer (e.g., 6.20 mm).
- Slice the whole object as normal to generate G-code.
- Open the G-code in a text editor.
- Find the layer comment PrusaSlicer inserts, like:
  ;LAYER:31
  ;Z:6.20
- Remove everything before the first move at or just below your target Z. Keep start-up code that re-heats and homes axes as needed, but remove prime lines and any bed-mesh if you can’t safely rerun them on the existing part.
- Insert a safe resume header:
  - Heat to your temps (M104/M109, M140/M190).
  - Home X and Y only (G28 X Y). Avoid homing Z onto your printed part.
  - Set Z safe height above the part (e.g., G1 Z15 F6000).
  - Move near the resume location, re-prime on a purge area if possible, then move to the first resume XY and set Z to the target layer Z.
- Save as a new file and print, carefully babysitting the first moves.
Warnings:
- Disable skirt/brim/prime line near the part to avoid crashing into your print.
- If using ABL/mesh: Running a full mesh probe will hit the part. Either skip it or use a saved mesh (if your firmware supports it).
- Ensure the filament path is already primed; manually extrude from the printer menu before starting.

4) Use “Cut” + Registration to physically resume
- If the lower part is already printed on the bed, remove it and align carefully, or leave it on the bed and:
  - Disable Z homing or homing Z at center with a higher Z-safe, or only home X/Y.
  - Use “Cut” at the resume Z and print only the upper part. The printer will only print the remaining layers onto the existing part.

5) Start at a specific layer for multi-process workflows
- In Preview, note the layer number.
- Add a height range modifier starting at that layer’s Z to apply a different filament profile, cooling, or speeds from that point onward.

Quick recipe for the common “failed mid‑print, want to resume” case:
- Note completed layer Z in Preview.
- Slice full model.
- Edit G-code:
  - Keep temperature commands.
  - Keep G28 X Y only; do not G28 Z.
  - Move Z to a safe height.
  - Seek the first layer at or above your Z (look for ;Z:…).
  - Remove prior G-code moves.
  - Optional: add a short purge off to the side.
- Start and monitor.

If you tell me your target Z (or layer number), your printer model/firmware (e.g., MK3S+, MK4, Mini+), and whether you’re resuming on an existing partial print, I can draft the exact G-code header for a safe resume.

USER [2025-10-07 13:43:58]: You failed to mention how to skip over the probing and other movements at the beginning of the gcode file.

ASSISTANT [2025-10-07 13:44:36]: You’re right—when resuming from mid-print, you usually must bypass the slicer’s start G-code (mesh probing, purge/prime lines, brims/skirts, wiping, etc.) or you’ll crash into the existing part. Here’s a concise, safe way to do it.

What to remove, what to keep
- Keep:
  - Temperature commands: M104/M109 (nozzle), M140/M190 (bed)
  - X/Y homing only: G28 X Y
  - Optional: set absolute modes: G90, M82 (if your file uses them)
- Remove or skip:
  - Z homing: G28 Z or bare G28
  - Bed leveling mesh probes: G29 (Marlin), BBL/PR sequences (Prusa MK4/Mini w/ Input Shaper), or any probing macro
  - Auto Z calibrations like G80/G81 (MK3/MK2 style mesh bed leveling)
  - Prime lines, wipe towers, intro lines, skirts/brims/rafts
  - Any “park to front-left and purge” moves that cross the part

Minimal safe resume header (generic Marlin/Prusa-style)
Place this at the top of your edited file before the first printing move at your target layer Z.

```
; --- RESUME HEADER (manual) ---
M140 S{bed_temp}        ; set bed temp
M104 S{nozzle_temp}     ; set nozzle temp
M190 S{bed_temp}        ; wait for bed
M109 S{nozzle_temp}     ; wait for nozzle

G90                     ; absolute positioning
M82                     ; absolute extrusion (if your gcode uses absolute E)
G28 X Y                 ; home X/Y only (do NOT home Z)
G92 E0                  ; reset extruder
G1 Z10 F6000            ; lift to safe Z above the part
; Optional: quick purge away from the model (adjust to a safe corner)
; G1 X5 Y5 F6000
; G1 Z0.6 F600
; G1 E6 F300             ; small prime
; G1 Z10 F1200

; If you use ABL: DO NOT run G29/G80 now. Either rely on a saved mesh:
; M420 S1                ; Marlin: enable last-saved mesh (if supported)
; or just proceed if your bed/part hasn’t moved.
; --- END RESUME HEADER ---
```

Then jump directly to the first layer you want to print
- Find the first layer at/above your resume height in the PrusaSlicer G-code:
  - Look for comments like:
    - ;LAYER:31
    - ;Z:6.20
- Delete everything before that layer’s first print move, except keep your resume header above.
- If the first move at that layer uses a low Z-hop that could hit the part, add an initial approach:
  - G1 X{start_x} Y{start_y} F6000
  - G1 Z{resume_z} F1200
  - Then let the original layer G-code continue.

How to identify and remove startup sequences by firmware/printer
- MK3S/MK2 variants (Marlin/Prusa firmware)
  - Remove: G28 (full), G80/G81 (mesh), intro line moves, wipe macros, skirts/brims.
  - Keep: M140/M190/M104/M109, G28 X Y.
  - Optional: M420 S1 to enable saved mesh if your firmware supports it. If not, skip mesh probing entirely.
- MK4/Mini+ with Input Shaper
  - Remove: any printer-specific start macro that probes or performs QGL/bed tilt, automatic flow calibration, purge line, etc.
  - Keep: temps, G28 X Y.
  - Note: Many IS start macros are embedded via M860/M862-like calls or custom macros—delete those lines.
- Generic Marlin with ABL (BLTouch/inductive)
  - Remove: G29.
  - Keep: G28 X Y, temps.
  - Optional: M420 S1 to recall saved mesh if you’re confident the part and bed haven’t moved.

Disable slicer-introduced features that can collide
- In PrusaSlicer for the resume print:
  - Set Skirt/Brim/raft to 0.
  - Disable “Prime line” (intro line) in the custom Start G-code or remove it in your edited file.
  - Ensure Z hop on travel is enabled if your part has tall features at resume.
  - Consider reducing first-resume-layer speed and flow slightly for safety.

Quick checklist
- Temperatures: set and wait (M190/M109).
- Homing: G28 X Y only, never Z.
- Leveling: do NOT probe; optionally restore saved mesh (M420 S1) if available.
- Height: move to a safe Z above the part before traversing.
- Purge: do a minimal purge off to the side, or manually pre-extrude from the printer menu.
- Start point: approach the first resume XY, then set Z to resume height and let the layer print.
- Supervise the first minute closely.

If you share:
- Target resume Z (or layer number from Preview),
- Start of the layer’s first XY move from your G-code,
- Your printer model/firmware,
I can produce the exact trimmed header and the first few lines ready to paste above your layer block.
