---
type: Fact
title: Sheep Size in Metric Aspire — Abacus ChatLLM session, 2026-02-25
source: abacus 
description: Sheep Size in Metric Aspire — Abacus ChatLLM session, 2026-02-25
source: abacus | session: abacus:10d425260e | date: 2026-02-25 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_projec
resource: agentmemory://memory/mem_myd55rth_774ee8024ee7
tags: ["abacus", "conversation", "chatllm", "abacus-session:10d425260e", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:22:14.878Z
source: agentmemory
strength: 7
---
# Content

Sheep Size in Metric Aspire — Abacus ChatLLM session, 2026-02-25
source: abacus | session: abacus:10d425260e | date: 2026-02-25 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/10d425260e.json | transcript: /home/davec/data/abacus-export/normalized/markdown/10d425260e.md
record-sha256: 67fea26a 7959d8f9 de48a5b4 159a7ad7 efd126dc 22b8ffa2 2083acaf 13f31a6f | content-sha256: 3c5f4154 447ee26d 84508429 dcf5e430 a58736d8 9a734fe8 1dc8ed75 d1701514
USER [2026-02-25 23:04:09]: In Vectric aspire can each sheet have its own size?

ASSISTANT [2026-02-25 23:05:16]: In Vectric Aspire, individual sheets within a single project file cannot have different sizes. The job dimensions (width, height, and thickness) are global settings that apply to every sheet in that specific `.crv3d` file.

If you need to work with different material sizes, some common workflows include:

*   **Multiple Project Files:** Create separate Aspire files for each material size. This is the most straightforward way to manage different stock dimensions.
*   **Oversized Master Sheet:** Set the job size to your largest piece of material and use the "Sheets" feature to organize parts. You can then manually draw rectangles representing your smaller physical stock pieces on specific sheets to ensure your toolpaths stay within those boundaries.
*   **Nesting on Different Sheets:** While the sheet boundary remains the same, you can nest different groups of vectors onto different sheets. You would just need to be mindful that the software's visual "white space" represents the same maximum area for all of them.

If you are looking to manage complex multi-material projects, you might find it helpful to use the **Sheet Manager** (usually found at the bottom of the 2D View or via the `Sheets` tab) to quickly switch between layouts, even if the outer boundary remains constant.
