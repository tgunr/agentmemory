---
type: Fact
title: # Compare Eufy and Xtool UV printers

source: hermes
session_id: local-255e2d8a5
description: # Compare Eufy and Xtool UV printers

source: hermes
session_id: local-255e2d8a5490eb0c1cb9802e7f6f30a223e40992dd021b94bb748186940e8eab
resource: hermes://session/local-255e2d8a5490eb0c1cb9802e7f6f30a
resource: agentmemory://memory/mem_mxk7cetx_b1c82e008ea4
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-13T09:30:00.807Z
source: agentmemory
strength: 7
---
# Content

# Compare Eufy and Xtool UV printers

source: hermes
session_id: local-255e2d8a5490eb0c1cb9802e7f6f30a223e40992dd021b94bb748186940e8eab
resource: hermes://session/local-255e2d8a5490eb0c1cb9802e7f6f30a223e40992dd021b94bb748186940e8eab

# Conversation

- **Session ID:** `local-255e2d8a5490eb0c1cb9802e7f6f30a223e40992dd021b94bb748186940e8eab`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-11T13:11:13Z
- **Messages:** 27
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 42132 in / 5815 out

---

### 👤 User — 2026-12-11T13:11:15Z

compare features and pricing between Eufy and Xtool UV printers

### 🤖 Assistant — 2026-12-11T13:11:27Z

<details><summary>Reasoning</summary>

The user asks about Eufy and xTool UV printers. This is product research. There's a skill "product-research" and "xtool-material-merge", "3d-printing". The product-research skill is relevant for researching products. Let me load it.

Also note: xTool makes UV printers? xTool has the "xTool F1 Ultra" laser... Actually xTool does have UV printer products? There's the "xTool UV printer" maybe... Eufy makes the "eufy UV printer" (eufyMake E1 UV printer). Yes, Anker/eufy launched eufyMake E1 UV printer. xTool has the "xTool MetalFab"? Hmm. Let me research with web search rather than assume.

Let me load product-research skill first.

</details>

**Tool call: skill_view**

```json
{
  "name": "product-research"
}
```

### 🤖 Assistant — 2026-12-11T13:11:32Z

<details><summary>Reasoning</summary>

Now research: Eufy (eufyMake) UV printer vs xTool UV printer. Let me search the web.

Known: eufyMake E1 UV printer (Anker) announced 2025, Kickstarter, ~$1,499? xTool has "xTool F1 Ultra" (laser), and xTool announced a UV printer? There's "xTool Screen Printer"? Hmm. Actually xTool does have the "xTool M1 Ultra" and... I recall xTool released "xTool UV printer"? Let me just search.

</details>

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import web_search\nfor q in [\"eufyMake E1 UV printer price specs\",\n          \"xTool UV printer price specs\",\n          \"eufy UV printer vs xTool UV printer comparison\"]:\n    r = web_search(q, limit=8)\n    print(\"###\", q)\n    for w in r[\"data\"][\"web\"]:\n        print(\"-\", w[\"title\"], \"|\", w[\"url\"])\n        print(\"  \", (w.get(\"description\") or \"\")[:300])\n"
}
```

### 🤖 Assistant — 2026-12-11T13:11:44Z

<details><summary>Reasoning</summary>

Two products: eufyMake E1 UV printer (Anker/eufy) and xTool O1 Omni printer. Let me fetch official pages for specs and pricing. Batch fetches.

Key pages:
- https://us.eufymake.com/products/eufymake-e1 (official product page)
- https://www.eufymake.com/product-parameter (specs)
- https://www.xtool.com/products/the-worlds-first-4-in-1-xtool-o1-omni-printer
- homeuvprinter.com/printers/xtool-o1-omni (third-party price/specs)
- theprinterreview.com/reviews/eufymake-e1-review (third-party)
- aaprintsupplyco.com eufy specs

Let me extract in parallel.

</details>

**Tool call: execute_code**

```json
{
  "code": "from hermes_tools import web_extract\nimport json\nurls = [\"https://us.eufymake.com/products/eufymake-e1\",\n        \"https://www.eufymake.com/product-parameter\",\n        \"https://www.xtool.com/products/the-worlds-first-4-in-1-xtool-o1-omni-printer\",\n        \"https://homeuvprinter.com/printers/xtool-o1-omni\",\n        \"https://aaprintsupplyco.com/products/eufymake-e1-uv-printer\"]\nr = web_extract(urls, char_limit=9000)\nfor res in r[\"results\"]:\n    print(\"=\"*80)\n    print(res[\"url\"], \"| ERROR:\", res.get(\"error\"))\n    c = res.get(\"content\") or \"\"\n    print(c[:9000])\n"
}
```

### 🤖 Assistant — 2026-12-11T13:11:53Z

<details><summary>Reasoning</summary>

Web extract backend unavailable (search-only). Per the skill: fall back to curl with desktop UA and strip tags. Let me do that in terminal or execute_code with terminal(). Note: scratch dir is /Users/davec/.hermes/cache/scratch. But my operational rule says always use /tmp for scratch. Rule 1 says use /tmp. However environment says scratch directory is ~/.hermes/cache/scratch and "never under the system temp dir". The operational rule has highest precedence: /tmp. Hmm, 
