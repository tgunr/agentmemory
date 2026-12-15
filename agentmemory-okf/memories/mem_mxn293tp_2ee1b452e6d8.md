---
type: Fact
title: # Proper Surfacing Order For Vacuum Beds

source: hermes
session_id: 0d7cdbb4088
description: # Proper Surfacing Order For Vacuum Beds

source: hermes
session_id: 0d7cdbb4088a
resource: hermes://session/0d7cdbb4088a

# Conversation

- **Session ID:** `0d7cdbb4088a`
- **Source:** webui
- **Mode
resource: agentmemory://memory/mem_mxn293tp_2ee1b452e6d8
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-14T09:26:56.525Z
source: agentmemory
strength: 7
---
# Content

# Proper Surfacing Order For Vacuum Beds

source: hermes
session_id: 0d7cdbb4088a
resource: hermes://session/0d7cdbb4088a

# Conversation

- **Session ID:** `0d7cdbb4088a`
- **Source:** webui
- **Model:** kilo-auto/balanced
- **Started:** 2026-06-29T10:56:31Z
- **Ended:** 2026-06-29T11:06:51Z
- **Messages:** 6
- **CWD:** `/Volumes/davec`
- **Tokens:** 18 in / 6823 out
- **Est. cost:** $0.0364

---

### 👤 User — 2026-06-29T10:56:31Z

Okay in this CNC carving of the text, notice how the left side is thinner than the middle. I had just resurfaced the top of the board so it should have been uniform completely across My question is, when I'm resurfacing the board, is it really necessary to resurface both the top and the bottom? Once it's surfaced on the top, the top should be parallel to the x-axis and y

[Attached files: /Users/davec/.hermes/webui/attachments/0d7cdbb4088a/image_1782730476_1ECB.jpg]

### 🤖 Assistant — 2026-06-29T10:58:05Z

<details><summary>Reasoning</summary>

The user is showing me a CNC carving of text where the left side appears thinner than the middle, and they're asking about whether it's necessary to resurface both the top and bottom of a board. Let me look at the image first to understand the issue.

The key insight here is about board thickness and parallelism. When you surface (face) one side of a board on a CNC, you're making that surface flat and level relative to the CNC's X-Y travel plane (the gantry). But if the bottom of the board is not flat/parallel, the board itself may have varying thickness - so even though the top is flat relative to the gantry, the bottom isn't parallel, which means the thickness varies across the board. This affects depth of cut consistency because the carve depth is measured from the top surface down, and if the bottom is uneven, you can get varying effective cutting depths.

Wait, actually let me think about this more carefully. If you're doing a carve/V-carve on the top surface, and you've surfaced the top, the tool path is defined relative to the gantry plane. The Z-depth of the carve is absolute from the top surface. So if the top is flat (surfaced), the carve depth should be uniform... unless there's something else going on.

The issue could be:
1. The board isn't sitting flat on the spoilboard when you surface it (bottom side has debris or isn't flat)
2. The board has varying thickness - the bottom isn't parallel to the top, so when you flip it or when you carve, the carving depth varies because the material thickness varies... but wait, carving depth is from the top down, so that shouldn't matter for the visual appearance of the carved text.

Actually, I think the issue might be about:
- When you surface the top, you assume the bottom is flat and parallel
- But if the bottom of the board isn't flat, the board might have a slight taper or wedge shape
- When you surface the top, you're making the top flat relative to the gantry, not relative to the bottom
- The problem described (left side thinner than middle in the carved letters) suggests that when carving the V-grooves for text, the depth of cut varies across the surface - which would happen if the top surface isn't truly uniform in thickness relative to the Z=0 reference

Wait, let me re-read. "The left side is thinner than the middle" - he's talking about the carved letter strokes being thinner in their stroke width on the left side. This could be because:
- The V-bit is cutting deeper on the right side (making wider V-grooves) because of board thickness variation
- If the board is thicker in the middle and thinner on the left, when you zero Z on the highest point of the surfaced top, the V-bit will cut deeper where the board surface dips lower after surfacing

Actually wait - if he resurfaced the top, the top should be uniform distance from the gantry. Let me think again...

The key issue: When you surface a board on the CNC, you're cutting the top surface to be flat and parallel to the gantry's X-Y plane. BUT - if the bottom of the board is uneven or not parallel, and you're holding the board down with tabs/clamps/double-sided tape 
