---
type: Fact
title: # need a ballpark range for an engraving test on…

source: hermes
session_id: lo
description: # need a ballpark range for an engraving test on…

source: hermes
session_id: local-0f536d479c67148cbce3792106a311712d248ad9567e4303daf3a2cbd93d0349
resource: hermes://session/local-0f536d479c67148cbc
resource: agentmemory://memory/mem_mxehoidc_01aa5009933a
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software/Xtool Studio"]
timestamp: 2026-12-08T09:20:48.566Z
source: agentmemory
strength: 7
---
# Content

# need a ballpark range for an engraving test on…

source: hermes
session_id: local-0f536d479c67148cbce3792106a311712d248ad9567e4303daf3a2cbd93d0349
resource: hermes://session/local-0f536d479c67148cbce3792106a311712d248ad9567e4303daf3a2cbd93d0349

# Conversation

- **Session ID:** `local-0f536d479c67148cbce3792106a311712d248ad9567e4303daf3a2cbd93d0349`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-12-03T21:54:26Z
- **Ended:** 2026-12-04T13:37:47Z
- **Messages:** 2
- **CWD:** `/Volumes/projects/Software/Xtool Studio`
- **Tokens:** 19176 in / 671 out

---

### 👤 User — 2026-12-03T21:54:27Z

need a ballpark range for an engraving test on basswood for an XTool P3 80-watt laser to run a test

### 🤖 Assistant — 2026-12-03T21:54:37Z

<details><summary>Reasoning</summary>

The user is asking for a ballpark range for engraving test on basswood for an xTool P3 80-watt laser. This is a technical question about laser engraving settings. Let me think about what I know.

xTool P3 is an 80W CO2 laser. Basswood is a soft wood commonly used for laser engraving. Ballpark engraving settings for basswood on an 80W CO2 laser:

- Speed: typically 200-300 mm/s for engraving (or 300-500 mm/s)
- Power: 15-30% (engraving, not cutting)
- DPI/lines per cm: 200-300 DPI or 200-300 lines/cm? Actually xTool uses lines/cm. Typically 200-300 lines/cm for engraving.
- Passes: 1

Let me provide a reasonable ballpark. Actually, I should be careful - these are approximate. Let me give a range and suggest a test matrix.

xTool P3 80W on basswood engraving:
- Speed: 200-400 mm/s
- Power: 15-25%
- Lines per cm (LPC): 100-200? Actually for engraving, typical is 200 lines/cm for fine detail, 100 for coarser.
- Passes: 1

Let me give a solid ballpark and a test matrix suggestion. I should mention it's approximate and to test on scrap.

</details>

Ballpark for **basswood engraving** on the **xTool P3 (80W CO2)**:

| Parameter | Starting point | Range to test |
|---|---|---|
| Speed | 300 mm/s | 200–400 mm/s |
| Power | 20% | 15–30% |
| Lines/cm | 200 | 100–300 |
| Passes | 1 | 1 |
| Air assist | Off/low | — |
| Focus | Auto | — |

**Notes:**
- Basswood is soft and burns easily — start on the **low-power side** (15–20%) to avoid scorching/over-darkening. If the mark is too faint, bump power or drop speed.
- For **photo engraving**, use the lower end (150–200 lines/cm) with halftone/dithering; for **vector/line art**, 100–150 lines/cm is usually plenty and faster.
- Run a **material test grid** (power vs. speed) on a scrap piece first — xTool Studio has a built-in material test that sweeps both axes, which is the fastest way to dial in your specific sheet thickness/finish.
- Basswood varies by supplier/moisture; a test on the actual stock you'll use beats any chart.

If you want, I can help set up a test-grid file or a specific speed/power matrix for your sheet.
