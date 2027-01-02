---
type: Fact
title: Setting Origin in LightBurn — Abacus ChatLLM session, 2025-10-08
source: abacus 
description: Setting Origin in LightBurn — Abacus ChatLLM session, 2025-10-08
source: abacus | session: abacus:9957ac030 | date: 2025-10-08 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_projec
resource: agentmemory://memory/mem_myd4rmj8_614b74d796bd
tags: ["abacus", "conversation", "chatllm", "abacus-session:9957ac030", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:11:12.190Z
source: agentmemory
strength: 7
---
# Content

Setting Origin in LightBurn — Abacus ChatLLM session, 2025-10-08
source: abacus | session: abacus:9957ac030 | date: 2025-10-08 | messages: 10
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_MINIMAL
raw: ~/data/abacus-export/raw/9957ac030.json | transcript: /home/davec/data/abacus-export/normalized/markdown/9957ac030.md
record-sha256: b0ced240 dbdf0e6c 34182861 354b997f 2e20d021 f869f01c bb1ca2a0 ef84d8be | content-sha256: 0d52b7e8 1f34e020 39333557 6abf9c22 45062e42 97669413 4ec491f9 8a375004
USER [2025-10-08 19:49:39]: In lightburn v2 where do you set the origin for camera alignment wizard for burning the index markers?

ASSISTANT [2025-10-08 19:49:51]: In LightBurn v2, the camera alignment “index markers” are burned relative to your current device origin and the machine’s homed coordinate system. You don’t set a special origin inside the Camera Alignment Wizard itself—the wizard assumes your normal workspace origin.

Here’s how to ensure the markers burn in the right spot:

1) Choose the correct device origin in Device Settings
- Go to Edit > Device Settings.
- Set the Origin (the colored corner buttons) to match your machine’s actual home corner (commonly front-left for many GRBL and back-right for many Ruida, but use whatever your controller homes to).
- Click OK.

2) Home the machine first
- Power on and home the laser so the controller knows absolute coordinates.
- Don’t jog after starting the wizard unless instructed; consistency matters.

3) Use the Camera Alignment Wizard
- Tools > Camera Alignment Wizard.
- Pick your material size and lens type.
- The wizard will place the index markers near the center area of your bed (within the camera view) based on your current device origin/coordinates.

4) If markers are off your material
- Put a sacrificial sheet that covers the intended burn area.
- Ensure your camera is mounted, focused, and sees the bed.
- If needed, adjust the test pattern position by moving the job origin (Start From = Absolute Coords is recommended during calibration) or by temporarily jogging the head, then restart the wizard.

Key settings that affect where the markers burn:
- Start From: Use “Absolute Coords” during camera calibration so LightBurn sends the pattern to fixed bed coordinates.
- Device Origin: Must match your controller’s homing corner.
- Bed size: Must match your machine in Device Settings so the pattern lands within the camera view.

If you’re unsure of your controller’s true origin, do this quick check:
- Home the machine, set Start From = Absolute Coords, draw a small square at X=10, Y=10, and frame it. The head should move to the near-origin corner. If it goes to the wrong side, your Origin setting is flipped—change it in Device Settings and try again.

USER [2025-10-08 21:53:07]: In Lightburn version 2, when I issue a move command or go to origin, the X and Y values are echoed back, but there is no G0 or G1 in front of it. What's going on here?

ASSISTANT [2025-10-08 21:53:24]: Short answer: It’s normal. LightBurn v2 changed how it reports/jogs for some controllers. You’re seeing “bare” X/Y values because LightBurn is sending a controller‑specific move (or using a preselected modal move), so the console echoes only the coordinates without an explicit G0/G1 prefix.

Why you might see this:
- Modal G-code: On GRBL/Marlin-style firmware, once G0 (rapid) or G1 (linear) is set, it stays “modal.” Subsequent moves can be sent as just X/Y/F, and the controller applies the last active mode. Many senders (including newer LightBurn builds) rely on this and don’t repeat G0/G1 every line.
- Controller-native commands: Ruida/Trocen/TopWisdom and some DSPs don’t speak raw G-code; LightBurn talks to them with their own protocol. The console shows position/move echoes as coordinates rather than literal G0/G1 commands.
- UI jog/move vs. job G-code: The jog panel often uses streamlined commands for responsiveness. When you actually run a job to a G-code device and save/export the G-code, you’ll see G0/G1 in the generated file.

How to verify everything’s fine:
- For G-code devices, try File > Save GCode for a small shape. Open the file—you should see proper G0/G1 and feeds there.
- In the Move panel, change Jog Mode or Speed, then jog again; behavior should be consistent.
- On GRBL, you can query modal state with $G in the Console. You’ll get something like [G0 G54 G90 G94 …], showing the active motion mode. Moves without G0/G1 will use that active mode.

If you actually need explicit G0/G1 echoed for debugging:
- Enable “Verbose output” or similar in Console (if available for your device).
- For GRBL/Marlin, send a G0 or G1 once to set the mode you want, then issue your moves; you can also use a macro that prefixes G0/G1 for each move.
- When precision matters (e.g., macros), include the G0/G1 in your macro lines so it’s explicit, regardless of modal state.

If you tell me your controller/firmware (e.g., GRBL 1.1h, Ruida RDC6442, etc.), I can give device-specific steps.

USER [2025-10-08 21:55:37]: Is the Snapmaker 2 controller aware of G0 and G1 being modal?

ASSISTANT [2025-10-08 21:55:44]: Yes. The Snapmaker 2.0 controller (running Marlin-based firmware) follows standard Marlin/GRBL-style modal behavior for motion modes:

- G0 (rapid) and G1 (linear) are modal. Once you set G0 or G1, that mode remains active until you change it.
- Subsequent moves can be sent as just X/Y/Z (and optionally F) without repeating G0/G1; the controller applies the last active motion mode.
- You can query the current modal state with the Marlin M114 (reports position) and, on GRBL-like controllers, $G. Snapmaker’s firmware doesn’t support $G, but you can make the mode explicit by issuing G0 or G1 before a sequence.

Practical tips:
- If you need guaranteed rapids vs feeds in a macro, prefix each line with G0 or G1 to be explicit.
- After connecting, you can send G0 once to ensure subsequent coordinate-only jogs use rapid mode.
- When exporting G-code from CAM, you’ll see explicit G0/G1 lines; LightBurn’s UI jogs may omit them because the mode is already set.

USER [2025-10-08 21:57:11]: That's not true. I just executed a G91 followed by a G0 followed by X10 and I get an unknown command X10.

ASSISTANT [2025-10-08 21:57:29]: You’re right to call that out—Snapmaker 2.0’s controller does not accept “bare” coordinate words the way GRBL typically does. On Snapmaker’s Marlin-based firmware, the parser expects a motion word (G0/G1) on the same line as the coordinates. If you send just “X10” after a prior G0, it will respond with “Unknown command” because a standalone X/Y/Z is not a valid G-code block for that firmware.

So for Snapmaker 2.0:
- G0/G1 are modal in the NIST/Marlin sense, but the firmware still requires a motion command in each block that contains coordinates.
- In practice, you must include G0 or G1 on every move line, e.g.:
  - G91
  - G0 X10
  - G0 Y-5
  - G1 X-3 F600

Why your test failed:
- After G91 (relative mode) and G0 (set rapid mode), sending “X10” alone is not a complete command for Snapmaker’s parser. It won’t reuse the prior G0 unless it’s on the same line.

What to do in LightBurn:
- Assume LightBurn will include G0/G1 on its generated job moves for Snapmaker profiles.
- For manual console commands or macros on Snapmaker, always write the motion word:
  - Relative jog: G91; G0 X10; G90
  - Feed move: G1 X-20 F1200

If you’d like, tell me your exact firmware version (e.g., Snapmaker2_V1.x.x) and I can confirm any nuances or workarounds, but the safe rule is: include G0/G1 on each move line for Snapmaker 2.0.

USER [2025-10-08 21:58:15]: How can I force light burn to use G0 and G1?

ASSISTANT [2025-10-08 21:58:30]: Short answer: Use a GCode device profile with “Use G0 moves” enabled, keep Start From = Absolute Coords for jobs, and put G0/G1 explicitly in your macros. LightBurn will always emit G0/G1 in saved/exported G-code for motion, but UI jog/Move panel may use controller-specific jogs.

Do this:

1) Confirm you’re on a GCode device profile
- Edit > Device Settings.
- Make sure your device is set up as a GCode controller (Snapmaker uses Marlin). If you accidentally picked a DSP profile (Ruida/Trocen), LightBurn won’t generate G-code.

2) Enable rapid moves (G0) in Device Settings
- Edit > Device Settings.
- Check “Enable G0 moves” or “Use G0 for rapid moves” (wording varies by version).
- Ensure “S-value max” matches your firmware and that “Inline power scale” is off unless you know you need it.

3) Make motion mode explicit in your macros or console usage
- LightBurn’s Console will accept whatever you type. For Snapmaker/Marlin, always include the motion word:
  - Example macro for relative jogging:
    - G91
    - G0 X10
    - G90
  - Example macro for feed move:
    - G1 X-20 F1200
- You can save these in the Console macros (right side of the Console panel).

4) Verify output G-code contains G0/G1
- Create a small test shape.
- File > Save GCode.
- Open the saved .gcode in a text editor—you should see lines like:
  - G0 X10 Y10
  - G1 X50 Y50 F1200 S300

5) If jogs still show bare coordinates in the Console
- That’s just the jog transport LightBurn is using; it doesn’t affect generated job code.
- To make jogs also send explicit G0/G1, avoid the Jog buttons and instead use your macros with G0/G1, or run moves from a small test file.

6) Snapmaker/Marlin-specific tips
- Set G90/G91 explicitly at job start (LightBurn usually outputs G90). If you rely on relative moves in macros, wrap them with G91 … G90 to restore state.
- If you see “Unknown command X…” from the Console, it means a standalone coordinate was sent—use G0/G1 on that same line.

If you share which LightBurn v2.x build you’re on, I can point you to the exact checkbox labels in that build’s Device Settings.
