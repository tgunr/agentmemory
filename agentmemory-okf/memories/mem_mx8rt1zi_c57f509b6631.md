---
type: Fact
title: # In xtool studio how can i export material…

source: hermes
session_id: local-4
description: # In xtool studio how can i export material…

source: hermes
session_id: local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1
resource: hermes://session/local-451b7e6f256757dfeb78af8
resource: agentmemory://memory/mem_mx8rt1zi_c57f509b6631
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Software/Xtool Studio"]
timestamp: 2026-12-08T09:21:17.233Z
source: agentmemory
strength: 7
---
# Content

# In xtool studio how can i export material…

source: hermes
session_id: local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1
resource: hermes://session/local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1

# Conversation

- **Session ID:** `local-451b7e6f256757dfeb78af8aa7c0a534e38a5748d8040935d0ae91f2d910a0a1`
- **Source:** local
- **Model:** kilo-auto/free
- **Started:** 2026-12-03T09:18:49Z
- **Messages:** 49
- **CWD:** `/Volumes/projects/Software/Xtool Studio`
- **Tokens:** 149214 in / 22918 out

---

### 👤 User — 2026-12-03T09:18:50Z

In xtool studio how can i export material settings from one material to another? I created a grid test for cutting basswood and it got saved in the material and then I ran another one for scoring but it created a new material so I need to combine those because it's the same material, just a different method

### 🤖 Assistant — 2026-12-03T09:18:57Z

<details><summary>Reasoning</summary>

The user is asking about XTool Studio (which appears to be a laser cutting/engraving software) and how to export/import material settings between materials. They created a grid test for cutting basswood, then another for scoring, and it created two separate materials when they want to combine them.

Let me search for information about XTool Studio and material settings management.

</details>

**Tool call: web_search**

```json
{
  "query": "XTool Studio export material settings combine materials grid test",
  "limit": 8
}
```

### 🤖 Assistant — 2026-12-03T09:19:09Z

<details><summary>Reasoning</summary>

The search results give me good information about how to export/import material settings in xTool Studio. Let me extract the key information from the official support articles. The user wants to combine two material entries (one for cutting, one for scoring) that are actually the same material (basswood).

From the results:
1. There's a "Material Setting" section on the home page where you can export/import in bulk
2. There's a "My Materials" management dialog in the material selection window where you can select materials and export/import
3. The export format is .mxs which includes settings and associated result images

For the user's specific case - they have two separate material entries for the same basswood (one for cutting, one for scoring) and want to combine them. The approach would be:
1. Export both materials
2. Import them into a single material entry
3. Or manually copy the parameter schemes from one to the other

Let me provide a clear answer based on the official documentation.

</details>

Based on the official xTool support documentation, here's how to handle this:

## Export/Import Material Settings in xTool Studio

**Two main methods:**

### Method 1: Home → Material Setting (bulk)
1. On the left sidebar of the home page, click **"Material Setting"**
2. Top-right: **Export** → saves all materials as `.mxs` file
3. **Import** → brings in a previously exported file

### Method 2: Material Selection Window → My Materials → Manage (selective)
1. Open material selector → **"My materials"** → click **"Manage"**
2. Check the materials you want → **Export** (selected only)
3. **Import to Cloud / Sync to Local** moves between cloud/local

---

## For Your Specific Case (Combining Cut + Score for Same Basswood)

The cleanest approach:

1. **Export both materials** using Method 2 (select each, export separately)
2. **Create a new unified material** (or edit one of them):
   - Material → My Materials → Add Material → name it "Basswood" (or edit existing)
   - In the material settings, you can add **multiple parameter schemes** under the same material:
     - Scheme 1: "Cut" — Processing Type: Cut, your grid test power/speed/passes
     - Scheme 2: "Score" — Processing Type: Score, your scoring grid test settings
3. **Delete the duplicate material** once schemes are consolidated

The `.mxs` export includes the matrix/test images too, so you won't lose your grid test references.

---

**Key insight:** A single material in xTool Studio can hold **multiple parameter schemes** (different processing types: Cut, Score, Engrave, etc.). You don't need separate material entries for the same physical material — jus
