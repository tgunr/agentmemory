---
type: Fact
title: # Drag Knife Toolpath For Aspire

source: hermes
session_id: 20260708_164821_7bd
description: # Drag Knife Toolpath For Aspire

source: hermes
session_id: 20260708_164821_7bd1ea
resource: hermes://session/20260708_164821_7bd1ea

# Conversation

- **Session ID:** `20260708_164821_7bd1ea`
- **So
resource: agentmemory://memory/mem_mxn2o6p3_91fb05f0a515
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-14T09:30:34.279Z
source: agentmemory
strength: 7
---
# Content

# Drag Knife Toolpath For Aspire

source: hermes
session_id: 20260708_164821_7bd1ea
resource: hermes://session/20260708_164821_7bd1ea

# Conversation

- **Session ID:** `20260708_164821_7bd1ea`
- **Source:** tui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-08T21:48:24Z
- **Ended:** 2026-08-26T17:29:28Z
- **Messages:** 11
- **CWD:** `/Users/davec`
- **Tokens:** 30 in / 2073 out
- **Est. cost:** $0.0242

---

### 👤 User — 2026-07-08T21:48:24Z

which toolpath is appropriate for a drag knive in Aspire?

### 🤖 Assistant — 2026-07-08T21:48:30Z

<details><summary>Reasoning</summary>

The user is asking about Vectric Aspire and drag knife toolpaths. I have a skill for this — `vectric-cam` is listed under cnc-cam category. Let me load it first.


</details>

**Tool call: skill_view**

```json
{
  "name": "vectric-cam"
}
```

### 🤖 Assistant — 2026-07-08T21:48:42Z

<details><summary>Reasoning</summary>

The user is asking about drag knife toolpaths in Aspire. Let me check the Aspire basics reference for drag knife information.

</details>

**Tool call: skill_view**

```json
{
  "name": "vectric-cam",
  "file_path": "references/aspire-basics.md"
}
```

**Tool call: web_search**

```json
{
  "query": "Vectric Aspire drag knife toolpath type"
}
```

### 🤖 Assistant — 2026-07-08T21:48:53Z

<details><summary>Reasoning</summary>

The key answer is that the Drag Knife Toolpath gadget in Aspire uses a **centerline profile-type** toolpath.

</details>

The **Drag Knife Toolpath** gadget in Aspire generates a **centerline profile-type** toolpath. Here's what you need to know:

### How It Works

- It's accessed via **Gadgets → Drag Knife Toolpath** (it's a built-in gadget, not a standard toolpath button)
- Your selected vectors become the basis for a **centerline profile** cut — meaning the blade cuts right on the vector line (no offset compensation like a router bit with "On/Outside/Inside" options)
- It automatically inserts **swivel (overcut) moves at corners** so the drag knife blade stays tangent to the cut direction through turns

### Key Settings in the Dialog

1. **Swivel Depth** — how deep the knife plunges to pivot at direction changes (usually just a score, like 0.5mm or less into the material)
2. **Cut Depth** — full material depth for the through-cut portions
3. **Feed Rate** — slower than router cutting — typically 100–400 IPM depending on material
4. **Direction** — climb vs. conventional doesn't matter much for drag knives

### What It's Good For

- Vinyl, cardstock, adhesive sheets, thin plastics, fabric
- Sticker/vinyl letter cutting (Donek-style drag knives)
- Anything where a router bit would be overkill and a blade tracks the vector perfectly

### Important Notes

- **Not available in VCarve or Cut2D** — it's Aspire-only (unless you buy the separate gadget license)
- Uses a **Donek-style drag knife** mounted in your spindle or a dedicated Z-axis holder
- The overcuts at corners leave small marks on waste material — orient your vectors so overcuts fall outside the finished part
- Test swivel depth on scrap first; too deep and the blade grabs, too shallow and it won't pivot cleanly

### 👤 User — 2026-07-08T22:01:22Z

[The user attached an image:
A high-angle, full shot of a white square with a purple border and several brown lines on a white background. The square is in the center of the image and has a purple border. The border is made of small, purple dashes. There are several brown lines that are curved and straight. The lines are arranged in a way that they form a pattern. The lines are all the same thickness and color. The background is white. The image is well-lit and the colors are vibrant. The square is the main focus of the image and is positioned in the center. The lines are arranged around the square in a way that they create a sense of movement and energy. The overall effect is one of balance and harmony. There are several small, black squares and circles scattered throughout the image. The squares are located at the corners of the square and at the midpoints of the sides. The circles are located at the ends of the brown lines. The squares
