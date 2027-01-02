---
type: Fact
title: Jointer Bowing Issue — Abacus ChatLLM session, 2026-05-03
source: abacus | sessi
description: Jointer Bowing Issue — Abacus ChatLLM session, 2026-05-03
source: abacus | session: abacus:155eb474df | date: 2026-05-03 | messages: 2
deployment: ChatLLM Super Agent Deployment (9b6a28428) | abacus_p
resource: agentmemory://memory/mem_myd5fd5c_e3426206a85c
tags: ["abacus", "conversation", "chatllm", "abacus-session:155eb474df", "abacus-deployment:9b6a28428", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:29:41.876Z
source: agentmemory
strength: 7
---
# Content

Jointer Bowing Issue — Abacus ChatLLM session, 2026-05-03
source: abacus | session: abacus:155eb474df | date: 2026-05-03 | messages: 2
deployment: ChatLLM Super Agent Deployment (9b6a28428) | abacus_project: chatllm-teams | type: SUPER_AGENT
models: unknown
raw: ~/data/abacus-export/raw/155eb474df.json | transcript: /home/davec/data/abacus-export/normalized/markdown/155eb474df.md
record-sha256: 9092101a 2e9d3313 e118588a 8c2b0461 396187fa 2214fc88 d177d810 f9c1bb48 | content-sha256: 04afca42 f66acdd5 9a4c86c7 21e6e5a9 df854f45 b28d34df 34159174 126a637b
USER [2026-05-03 18:25:13]: I'm running a two-surfaced board through my jointer and it appears that the center is more open than the ends. In other words it's bowed. What would be causing this on a jointer?

ASSISTANT [2026-05-03 18:25:41]: I'll help you figure out what's causing that bow on your jointer.

If your jointer is creating a **bow (convex curve)** on your board—where the center is higher than the ends—the most likely causes are:

## **1. Outfeed Table Set Too High** (Most Common)
- If the outfeed table is even slightly higher than the cutterhead at top dead center, the board will be lifted as it exits the cut
- This causes the middle to remain higher while the ends get cut more
- **Fix**: Lower the outfeed table so it's exactly level with the cutterhead knives at their highest point

## **2. Infeed Table Set Too Low**
- An infeed table that's too far below the outfeed creates too aggressive a cut
- Can contribute to uneven material removal
- **Fix**: Check that your infeed/outfeed tables are parallel and adjust depth of cut appropriately

## **3. Improper Feed Pressure/Technique**
- Starting with too much pressure on the infeed side, then not shifting pressure to the outfeed side as the board passes over the cutterhead
- This can cause the board to ride up slightly in the middle
- **Fix**: Start with pressure on the infeed table, then shift pressure to the outfeed table once enough board has passed the cutterhead

## **4. Cutterhead Knives Not Properly Set**
- Knives set unevenly or not at the correct height relative to the outfeed table
- **Fix**: Use a dial indicator or straightedge to verify knives are exactly at outfeed table height

## **Quick Test**
Place a reliable straightedge across both tables spanning the cutterhead. The outfeed table and the knives at top dead center should just barely kiss the straightedge—no gap, no lifting.

The outfeed table height is almost always the culprit in this scenario.
