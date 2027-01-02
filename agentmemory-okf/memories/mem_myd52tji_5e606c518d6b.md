---
type: Fact
title: Adding Tool Type in Aspire — Abacus ChatLLM session, 2026-02-11
source: abacus |
description: Adding Tool Type in Aspire — Abacus ChatLLM session, 2026-02-11
source: abacus | session: abacus:6472d2511 | date: 2026-02-11 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project:
resource: agentmemory://memory/mem_myd52tji_5e606c518d6b
tags: ["abacus", "conversation", "chatllm", "abacus-session:6472d2511", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:19:56.597Z
source: agentmemory
strength: 7
---
# Content

Adding Tool Type in Aspire — Abacus ChatLLM session, 2026-02-11
source: abacus | session: abacus:6472d2511 | date: 2026-02-11 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/6472d2511.json | transcript: /home/davec/data/abacus-export/normalized/markdown/6472d2511.md
record-sha256: e024f2ff 36a2c566 222e4dac 87bb2eec a8fe9a87 42652e4b 34b6132e afb89d9b | content-sha256: 1dad4fdb 6894dbf4 9d79d63d cc6c50eb ef99fd7b 98d2e7ed 1ce1af70 b7818255
USER [2026-02-11 16:57:58]: How can I add a new tool type for laser engraving in Vectric Aspire?

ASSISTANT [2026-02-11 16:58:11]: To add a new tool type for laser engraving in Vectric Aspire, you need to access the **Tool Database**. While the software has predefined categories like the V-Bit shown in your first image, laser tools are handled slightly differently depending on your version of Aspire.

#### Accessing the Tool Database
You can open the Tool Database by clicking the **Select...** button in the Toolpaths pane (as seen in your second image) or by going to the **Toolpaths** menu at the top and selecting **Tool Database**.

#### Adding the Laser Tool
Once the Tool Database window is open, follow these steps:

*   **Create a New Tool**: Click the **Add Tool** button (usually a plus icon or a "New" button at the bottom left of the tool list).
*   **Select Tool Type**: In the **Tool Type** dropdown menu (which currently says "V-Bit" in your screenshot), look for **Laser Cutter**. If you are using an older version of Aspire that does not have a specific "Laser" type, many users create a "Category" named Laser and use an **End Mill** with a very small diameter (e.g., 0.005 inches) to represent the laser beam width (kerf).
*   **Set Geometry**: Enter the **Diameter** of your laser beam. This is typically very small, often between 0.002" and 0.01".
*   **Cutting Parameters**: Set your **Stepover**. For engraving or "hatching" fills, a stepover of 10% to 20% is common to ensure the lines overlap enough for a solid burn.
*   **Feeds and Speeds**: This is the most critical part for a laser.
    *   **Spindle Speed**: In many laser post-processors, this value controls the **Laser Power** (often 0-100 or 0-255).
    *   **Feed Rate**: This determines how dark the burn is. Slower speeds result in deeper/darker burns.
*   **Save the Tool**: Give it a descriptive name like "Laser Engraver - 0.005 Kerf" and click **Apply** or **OK**.

#### Using the Laser Toolpath
Note that simply adding the tool is only half the process. To actually generate laser code, you should use the **Laser Cut-and-Fill** toolpath strategy if your version of Aspire supports it (found in the Toolpaths tab). If you are using a standard **2D Profile Toolpath** (like in your second image), ensure your **Post Processor** is specifically designed for a laser, as it needs to convert "Spindle On/Off" commands into "Laser On/Off" commands.
