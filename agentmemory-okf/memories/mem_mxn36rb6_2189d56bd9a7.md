---
type: Fact
title: # Check eufy UV 1 bed size

source: hermes
session_id: eed4ecd6b94e
resource: he
description: # Check eufy UV 1 bed size

source: hermes
session_id: eed4ecd6b94e
resource: hermes://session/eed4ecd6b94e

# Conversation

- **Session ID:** `eed4ecd6b94e`
- **Source:** webui
- **Model:** kilo-auto
resource: agentmemory://memory/mem_mxn36rb6_2189d56bd9a7
tags: ["okf", "okf-hermes", "hermes", "hermes://session/eed4ecd6b94e"]
timestamp: 2026-12-14T09:45:01.742Z
source: agentmemory
strength: 7
---
# Content

# Check eufy UV 1 bed size

source: hermes
session_id: eed4ecd6b94e
resource: hermes://session/eed4ecd6b94e

# Conversation

- **Session ID:** `eed4ecd6b94e`
- **Source:** webui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-16T14:52:04Z
- **Messages:** 5
- **Tokens:** 12 in / 519 out
- **Est. cost:** $0.0094

---

### 👤 User — 2026-07-16T14:52:04Z

What is the bed size for eufy uv 1

### 👤 User — 2026-07-16T14:53:38Z

What is the bed size for eufy uv 1

### 🤖 Assistant — 2026-07-16T14:54:03Z

<details><summary>Reasoning</summary>

The user is asking about the bed size for the Eufy UV 1 printer. This is a UV flatbed printer, and I have some knowledge about UV printing from my skills. Let me check if I have relevant information in my skills or memory.

From my memory, I know: "TX-based. UV printing: 330×410mm bed, textured double-sided."

But wait - that might be referring to a different printer. Let me check my UV printing skill for more details, and also do a web search to confirm the Eufy UV 1 bed size specifically.

Actually, looking at my memory more carefully: "TX-based. UV printing: 330×410mm bed, textured double-sided. Prusa XL (suede bed) for jigs." - This seems to be about the user's own setup, not necessarily the Eufy UV 1.


I should search for the Eufy UV 1 specifications directly to get the accurate bed dimensions.

</details>

**Tool call: web_search**

```json
{
  "query": "Eufy UV 1 bed size print area specifications"
}
```

### 🤖 Assistant — 2026-07-16T14:54:11Z

<details><summary>Reasoning</summary>

The user is asking about the "Eufy UV 1" which appears to be the EufyMake E1 UV Printer. The search results give clear specs.

</details>

The **EufyMake E1** UV printer has a **standard print bed size of 330 × 420mm** (roughly 13" × 16.5", A3 format).

Key specs:
- **Max print area:** 330 × 420mm
- **Max print height:** 100mm (with ~175mm clearance on the standard platform)
- **Max print thickness:** up to 5mm
- **Weight limit:** 1.5kg on the bed
- There's also a **mini bed** option with a max print area of ~89 × 333mm (3.5" × 13.1")
- A **rotary attachment** is available for drinkware

This is very close to your current setup's 330 × 410mm bed — essentially the same printable width with a tiny bit more length on the Eufy.
