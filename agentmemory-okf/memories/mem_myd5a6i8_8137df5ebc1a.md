---
type: Fact
title: Supermicro Server Won't Power On — Abacus ChatLLM session, 2026-03-24
source: ab
description: Supermicro Server Won't Power On — Abacus ChatLLM session, 2026-03-24
source: abacus | session: abacus:afd82b168 | date: 2026-03-24 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_pr
resource: agentmemory://memory/mem_myd5a6i8_8137df5ebc1a
tags: ["abacus", "conversation", "chatllm", "abacus-session:afd82b168", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:25:39.912Z
source: agentmemory
strength: 7
---
# Content

Supermicro Server Won't Power On — Abacus ChatLLM session, 2026-03-24
source: abacus | session: abacus:afd82b168 | date: 2026-03-24 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/afd82b168.json | transcript: /home/davec/data/abacus-export/normalized/markdown/afd82b168.md
record-sha256: ffcfb272 c106d595 53822ad6 b9698651 cc494b04 cf900861 3817052b 0dac4bd9 | content-sha256: c4912a22 21cb31da a9715daf 7c805fbc d45d2da4 a1b42dd0 f3678119 06e57d8a
USER [2026-03-24 21:48:28]: Supermicro SuperStorage 6048R-E1CR36N I shut down this server to move it and now I have plugged back in the power supply. The power supply lights are both on on both power supplies, but pressing the power on button does nothing.

ASSISTANT [2026-03-24 21:48:43]: It is common for Supermicro servers like the **SuperStorage 6048R-E1CR36N** to experience a "no-power" state after being moved, even if the power supply LEDs are green. This usually indicates that the standby power is present, but the system is failing to initiate the full power-on sequence.

Based on the [Supermicro 6048R-E1CR36N User Manual](https://www.manualslib.com/manual/2259435/Supermicro-6048r-E1cr36n.html), here are the troubleshooting steps to resolve this:

#### 1. Check the Control Panel Connection
During a move, the internal ribbon cable connecting the front control panel (where the power button is) to the motherboard can become loose.
*   Open the chassis cover.
*   Locate the **JF1** header on the motherboard (X10DRi-T4+).
*   Ensure the ribbon cable from the front panel is securely seated. If it looks connected, unplug and replug it to ensure a firm contact.

#### 2. Use the IPMI Web Interface
Since your power supply lights are on, the BMC (Baseboard Management Controller) should be active.
*   Connect a network cable to the dedicated **IPMI LAN port** on the back of the server.
*   Access the IPMI web interface from another computer using the server's IP address.
*   Navigate to **Remote Control > Power Control** and try to "Power On" the system from there. If this works, your physical power button or its cable is likely faulty.

#### 3. Reseat Components
Vibrations during a move can cause components to shift slightly, triggering a safety "no-start" condition.
*   **Power Supplies:** Pull both power supplies out slightly and slide them back in until they click firmly.
*   **Memory/Cards:** If the server still won't start, try reseating the RAM modules and any PCIe add-on cards. A slightly unseated card can prevent the motherboard from completing the power-up handshake.

#### 4. Clear the CMOS
If the BIOS has entered a hung state due to the power cycle:
*   Unplug both power cables.
*   Locate the CMOS battery on the motherboard and remove it for 30 seconds, or use the **JBT1** jumper (contacting the two pads with a screwdriver) to reset the CMOS.
*   Plug the power back in and wait 1-2 minutes for the BMC to heartbeat (look for a blinking green LED on the motherboard) before pressing the power button.

#### 5. Check for "Power Fail" LED
Look at the front control panel. If the **Power Fail LED** (usually indicated by a lightning bolt or red icon) is lit or blinking, it indicates a power distribution issue within the chassis rather than a button failure.

If none of these steps work, you may want to try a "Minimum to POST" configuration by removing all but one CPU and one stick of RAM to see if the system will trigger.
