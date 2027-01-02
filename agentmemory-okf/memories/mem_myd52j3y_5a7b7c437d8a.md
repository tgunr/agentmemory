---
type: Fact
title: Uniform Text Box Font Size — Abacus ChatLLM session, 2026-02-08
source: abacus |
description: Uniform Text Box Font Size — Abacus ChatLLM session, 2026-02-08
source: abacus | session: abacus:123d9fb0c0 | date: 2026-02-08 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project
resource: agentmemory://memory/mem_myd52j3y_5a7b7c437d8a
tags: ["abacus", "conversation", "chatllm", "abacus-session:123d9fb0c0", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:19:43.556Z
source: agentmemory
strength: 7
---
# Content

Uniform Text Box Font Size — Abacus ChatLLM session, 2026-02-08
source: abacus | session: abacus:123d9fb0c0 | date: 2026-02-08 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/123d9fb0c0.json | transcript: /home/davec/data/abacus-export/normalized/markdown/123d9fb0c0.md
record-sha256: 1f84b9b2 89e11b9f 61b1d39a 26f57a68 f319ad5a 8689642a 2e60fe89 d007fc5b | content-sha256: fadb10e3 284b0415 496b82c9 5ff2255d 57e8d780 ce223fdc 32d34982 f31eda3e
USER [2026-02-08 20:54:17]: How do I make multiple text boxes all the same font size?

ASSISTANT [2026-02-08 20:54:24]: To make multiple text boxes the same font size in Vectric software (like VCarve or Aspire), you can use the following methods:

#### Method 1: Using the "Draw Text Within a Vector Box" Tool
If you have specific areas (rectangles) where the text needs to go, this is the most efficient way to ensure consistency.

1.  Select all the text boxes you want to adjust.
2.  Open the **Draw Text Within a Vector Box** tool from the Drawing tab.
3.  Instead of choosing "Size Hub to Fit," select the **Fixed Font Size** option.
4.  Enter your desired font size. This will force all selected text objects to that exact height regardless of how much text is in each box.

#### Method 2: Using the "Edit Text" Tool (Manual Sync)
If you are using the standard "Draw Text" tool:

1.  Select one text box and open the **Draw Text** tool to see its current "Text Height."
2.  Note that value (e.g., 0.5 inches).
3.  Select all other text boxes you want to change (hold **Shift** while clicking them).
4.  With all of them selected, open the **Draw Text** tool again.
5.  Type the desired height into the **Text Height** box and click **Apply**. All selected text will update to that specific size.

#### Method 3: The "Transform" Tool (Visual Scaling)
If you want to match them visually without knowing the exact point size:

1.  Select all the text objects.
2.  Press **T** on your keyboard to open the **Set Selected Object Size** tool.
3.  Ensure **Link XY** is checked so the text doesn't distort.
4.  Enter a specific **Height** value. This will make the bounding boxes of the text the same height, though keep in mind that words with descenders (like 'y' or 'g') might look slightly different than words without them.

For the most professional look in CNC projects, **Method 2** is usually preferred because it ensures the "Cap Height" (the height of capital letters) is mathematically identical across all your labels or text blocks.
