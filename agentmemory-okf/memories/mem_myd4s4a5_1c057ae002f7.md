---
type: Fact
title: Lightburn Z-Axis Movements — Abacus ChatLLM session, 2025-10-12
source: abacus |
description: Lightburn Z-Axis Movements — Abacus ChatLLM session, 2025-10-12
source: abacus | session: abacus:4397946fd | date: 2025-10-12 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project:
resource: agentmemory://memory/mem_myd4s4a5_1c057ae002f7
tags: ["abacus", "conversation", "chatllm", "abacus-session:4397946fd", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:11:35.984Z
source: agentmemory
strength: 7
---
# Content

Lightburn Z-Axis Movements — Abacus ChatLLM session, 2025-10-12
source: abacus | session: abacus:4397946fd | date: 2025-10-12 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: ?
models: RouteLLM, OPENAI_GPT5_LOW
raw: ~/data/abacus-export/raw/4397946fd.json | transcript: /home/davec/data/abacus-export/normalized/markdown/4397946fd.md
record-sha256: 38fa8b93 7170169a 3e11eb77 d6185fa2 14218060 e42eac58 99ca4b3d e15eee2e | content-sha256: 76192ac1 c10ce5e1 d6e8cc73 eb7dd09b 107b5625 31575234 320c89f9 e7327025
USER [2025-10-12 15:12:35]: Research why Lightburn is using relative movements for the Z-axis when I do not have relative set in the settings.

ASSISTANT [2025-10-12 15:13:48]: Here are the most common reasons LightBurn will “act” like it’s doing relative Z moves even when you think it’s set to absolute, plus how to verify and fix each one.

Likely causes
1) You’re starting the job from “Current Position”
- On GCode devices, LightBurn switches the program to relative mode (G91) for Current Position jobs. That makes Z relative too, regardless of your Z setting, because most controllers don’t allow XY absolute with Z relative (the modal applies to all axes). Save the GCode (File > Save GCode) and check the header: if you see G91, the whole job is in relative mode.
- On DSP (e.g., Ruida), LightBurn’s logic for Current Position also favors relative Z behavior. This is by design to keep Z safe when absolute zero isn’t known. See the docs on “Relative Z moves only” and how Current Position interacts with material height and offsets [Device Settings docs, Z Control](https://docs.lightburnsoftware.com/UI/DeviceSettings.html). Also see community discussions noting Z behaves relatively in many Current Position scenarios [forum example](https://forum.lightburnsoftware.com/t/how-can-i-use-absolute-z-coordinates-when-starting-from-current-position/74027).

How to fix:
- If you need absolute Z, run from Absolute Coords (or User Origin) instead of Current Position.
- Or keep Current Position, but accept that Z will be relative and set Z Offset/Z Step per Pass to what you want.

2) Z axis is not homed (controller doesn’t know absolute Z=0)
- If Z hasn’t been homed or auto-focused, the controller may assume a huge default Z position (e.g., 3000 mm or 10000 mm). Then any “absolute” Z target produces unexpected motion, so LightBurn (and users) often switch to relative Z to avoid crashes. This can look like “LightBurn is forcing relative.”
- Several Ruida threads explain this: the controller shows a large Z value until homed; using relative Z avoids the problem, or you must home/auto-focus Z first and set the offsets correctly [discussion with screenshots and explanation](https://forum.lightburnsoftware.com/t/what-is-happening-with-my-z-axis/87648).

How to fix:
- Home/auto-focus the Z axis before jobs so the controller has a true Z=0, then use absolute Z via Material Height.
- In Ruida: verify Machine Settings (Home Offset, Focus Distance) are correct so Z=0 corresponds to your intended reference after homing [same thread as above](https://forum.lightburnsoftware.com/t/what-is-happening-with-my-z-axis/87648).

3) Running via “Start” vs “Send” on Ruida
- Older LightBurn behavior: when streaming (“Start”) with Material Height, some users saw the bed move by the material thickness every time the job was re-run, i.e., it behaved incrementally. When using “Send” and running from the panel, it moved to the absolute height each time. This looked like “relative Z” despite settings [discussion and dev acknowledgement](https://forum.lightburnsoftware.com/t/z-moves-not-as-expected/12145).
- This has been improved in later versions, but if you’re seeing it, confirm your version and try “Send” to compare behavior.

How to fix:
- Update LightBurn to the latest version if you’re on an old build.
- Try “Send” and run from the controller; if that honors absolute Z while “Start” doesn’t, you’re hitting the streaming case.

4) Material height = 0 with Relative Z disabled
- Docs warn: if Z is enabled and Relative Z Moves Only is OFF, LightBurn expects a valid Material height; otherwise moves may be unsafe or appear wrong [docs](https://docs.lightburnsoftware.com/UI/DeviceSettings.html).
- If you’re expecting absolute behavior, you must set Material (Cuts/Layers) thickness and ensure the controller’s Z=0 is meaningful (homed).

5) “Optimize Z moves” and per-layer Z settings
- Optimize Z Moves can change when Z moves happen, which can look “relative” if you’re watching Z between shapes. It doesn’t change absolute vs relative math, but it changes the timing/order and only moves when needed [forum test details](https://forum.lightburnsoftware.com/t/setting-z-axis-to-move-once-per-layer/137958) and [docs](https://docs.lightburnsoftware.com/UI/DeviceSettings.html).
- Also note: Z Offset and Z Step per Pass are relative to the starting Z for the layer/pass. That’s expected.

Quick checks to pinpoint your case
- Controller type: Ruida/DSP or GRBL/Marlin?
- Start From mode: Current Position, User Origin, or Absolute Coords?
- Is Z homed/auto-focused before you start?
- If GRBL/Marlin: Save GCode and look for G90 vs G91 (absolute vs relative). If you see G91 in Current Position jobs, Z will also be relative.
- On Ruida: Try “Send” vs “Start” and compare.
- Device Settings: Ensure “Enable Z axis” is on, “Relative Z moves only” is actually off, “Reverse Z direction” is correct, and set Material height in the Cuts/Layers panel.

If you share:
- Your controller (Ruida model or GRBL/Marlin),
- Start From mode,
- A saved GCode header (for GCode devices), or
- A screenshot of Device Settings Z Control and your Cut/Layer Z fields,
I can tell you exactly which of the above is causing the relative behavior and give you the precise setting changes.
