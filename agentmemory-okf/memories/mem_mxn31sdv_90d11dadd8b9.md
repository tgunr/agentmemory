---
type: Fact
title: # Eufy UV 1 Custom Layer Order

source: hermes
session_id: b31b3fcf2d2b
resource
description: # Eufy UV 1 Custom Layer Order

source: hermes
session_id: b31b3fcf2d2b
resource: hermes://session/b31b3fcf2d2b

# Conversation

- **Session ID:** `b31b3fcf2d2b`
- **Source:** webui
- **Model:** kilo-
resource: agentmemory://memory/mem_mxn31sdv_90d11dadd8b9
tags: ["okf", "okf-hermes", "hermes", "hermes://session/b31b3fcf2d2b"]
timestamp: 2026-12-14T09:41:09.453Z
source: agentmemory
strength: 7
---
# Content

# Eufy UV 1 Custom Layer Order

source: hermes
session_id: b31b3fcf2d2b
resource: hermes://session/b31b3fcf2d2b

# Conversation

- **Session ID:** `b31b3fcf2d2b`
- **Source:** webui
- **Model:** kilo-auto/balanced
- **Started:** 2026-07-09T12:32:34Z
- **Messages:** 14
- **Tokens:** 60 in / 9023 out
- **Est. cost:** $0.0653

---

### 👤 User — 2026-07-10T16:25:54Z

using eufy uv 1 printer i need to print the first layer black then white then call, how do i do this

### 🤖 Assistant — 2026-07-10T16:26:01Z

<details><summary>Reasoning</summary>

The user is asking about printing on a Eufy UV 1 printer, specifically about print order: first layer black, then white, then color (I think "call" is a typo for "color"). This is about UV printing technique - specifically CMYK+W (white) printing order. Let me check if there's a relevant skill for UV printing.


</details>

**Tool call: skill_view**

```json
{
  "name": "uv-printing"
}
```

### 🤖 Assistant — 2026-07-10T16:26:08Z

<details><summary>Reasoning</summary>

The user is asking about how to print multi-layer on their eufy UV printer — specifically first layer black, then white, then "call" (which likely means "color" — the CMYK color layer). Let me also check the eufy Make E1 specs reference for printer-specific details.


</details>

**Tool call: skill_view**

```json
{
  "name": "uv-printing",
  "file_path": "references/eufymake-e1-specs.md"
}
```

### 🤖 Assistant — 2026-07-10T16:26:37Z

<details><summary>Reasoning</summary>

The user wants to know how to print black first, then white, then clear (they said "call" but clearly mean "clear" varnish) on their eufyMake E1 UV printer. I have good context on the printer. Let me give them practical guidance on layer ordering for UV printing.

This isn't really a skill lookup question - it's a workflow question about print layer order. Let me answer directly from what I know about UV printing and the E1.

</details>

Here's how to set up a **Black → White → Clear** print on your eufyMake E1:

## In the EufyMaker App (Print Settings)

The E1 uses **CMYKWW** channels (CMYK + White + White) plus a clear varnish. You need to enable multiple passes in the print dialog:

### Print Order Setup

| Pass | Ink | Purpose |
|------|-----|---------|
| 1 | **Black (K)** | Base image / artwork |
| 2 | **White (W)** | Backing layer for opacity + vibrancy |
| 3 | **Clear (Gloss)** | Protective topcoat |

### How to Configure

1. **Open your image** in EufyMaker software
2. **Enable Multi-Pass / Multi-Layer printing** — look for the layer or pass settings in the print dialog
3. **Set Pass 1: Black only** — this lays down your image as a black base
4. **Set Pass 2: White** — prints a white layer over (or under, depending on mode) the black for opacity
5. **Set Pass 3: Gloss/Clear** — protective varnish on top

## What Each Layer Does

- **Black first** — anchors your image directly to the substrate. This is common when printing on dark or metallic blanks (like your zinc/aluminum coins) where the base color affects the final look
- **White second** — builds opacity so the black reads true without the substrate color bleeding through
- **Clear last** — scratch/UV protection + gloss finish

## Key Points

⚠️ **Curing between layers:** On dark substrate blanks, the black absorbs more UV energy and heats up. If you're doing all 3 passes in one go (which the E1 does sequentially), the built-in LED curing handles this per-pass. Just make sure media height is set correctly for the blank thickness (~2.5–3mm for your coins).

**For dark/metallic substrates specifically (your use case):** The black → white order means you're getting a high-contrast image where the black defines your artwork and the white behind it makes sure nothing from the metal shows through.

**If you're printing on a light/white substrate instead**, you can skip the white layer entirely (just Black + Clear) — you don't need the white backing when printing on white.

What substrate are you printing on? That'll help me confirm the layer order is optimal for your specific case.

### 👤 User — 2026-07-10T16:31:
