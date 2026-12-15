---
type: Fact
title: # Outdoor Suitability of UV Printed Objects

source: hermes
session_id: 20260729
description: # Outdoor Suitability of UV Printed Objects

source: hermes
session_id: 20260729_124413_f186cb
resource: hermes://session/20260729_124413_f186cb

# Conversation

- **Session ID:** `20260729_124413_f18
resource: agentmemory://memory/mem_mxn2e0zr_60486ad59f7a
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/uv"]
timestamp: 2026-12-14T09:33:53.726Z
source: agentmemory
strength: 7
---
# Content

# Outdoor Suitability of UV Printed Objects

source: hermes
session_id: 20260729_124413_f186cb
resource: hermes://session/20260729_124413_f186cb

# Conversation

- **Session ID:** `20260729_124413_f186cb`
- **Source:** desktop
- **Model:** kilo-auto/efficient
- **Started:** 2026-07-29T17:44:14Z
- **Ended:** 2026-08-06T16:34:46Z
- **Messages:** 31
- **CWD:** `/Volumes/projects/uv`
- **Tokens:** 86488 in / 10008 out
- **Est. cost:** $0.0939

---

### 👤 User — 2026-07-29T17:44:16Z

I need you to do a deep dive on the suitabilty of UV printed objects and decals used outdoors. UV sensitivity, life span, color fade, weathering, etc. Create a comprehensive markdown document of the findings.

### 🤖 Assistant — 2026-07-29T17:44:26Z

<details><summary>Reasoning</summary>

The user wants a comprehensive research document on UV printed objects and decals used outdoors - covering UV sensitivity, lifespan, color fade, weathering, etc. This is a research task that will produce a markdown document.

Let me first load the relevant skills to see if there's existing knowledge I should incorporate, then do web research to gather comprehensive information.

Let me load the uv-printing skill first since it's directly relevant, and also start web searches in parallel.


</details>

**Tool call: skill_view**

```json
{
  "name": "uv-printing"
}
```

**Tool call: web_search**

```json
{
  "query": "UV printed decals outdoor lifespan UV resistance color fading weathering",
  "limit": 10
}
```

**Tool call: web_search**

```json
{
  "query": "UV ink outdoor durability UV degradation photodegradation polymer",
  "limit": 10
}
```

### 🤖 Assistant — 2026-07-29T17:44:38Z

**Tool call: web_extract**

```json
{
  "urls": [
    "https://www.sfbaysigns.com/notes/uv-printing-pigments-scientific-analysis-of-lightfastness-and-outdoor-durability",
    "https://www.eufymake.com/blogs/maintenance-guides/how-long-does-uv-printing-last",
    "https://coldesi.com/uv-printers/the-longevity-and-durability-of-uv-dtf-decals/",
    "https://www.sticketch.com/blogs/news/why-can-uv-laminated-stickers-still-fade-outside",
    "https://labelingad.com/uv-cured-ink-durability/"
  ],
  "char_limit": 20000
}
```

### 🤖 Assistant — 2026-07-29T17:44:41Z

**Tool call: web_search**

```json
{
  "query": "UV ink lightfastness pigment stability outdoor exposure fade resistance",
  "limit": 10
}
```

**Tool call: web_search**

```json
{
  "query": "UV printed decals outdoor lifespan weathering temperature cycling freeze thaw",
  "limit": 10
}
```

### 🤖 Assistant — 2026-07-29T17:44:45Z

**Tool call: terminal**

```json
{
  "command": "\nfind /Volumes/projects/uv -name \"*.md\" -type f | head -20\n"
}
```

### 🤖 Assistant — 2026-07-29T17:44:52Z

**Tool call: read_file**

```json
{
  "path": "/Volumes/projects/uv/notes/brief.md"
}
```

### 🤖 Assistant — 2026-07-29T17:44:59Z

**Tool call: terminal**

```json
{
  "command": "\ncurl -s \"https://www.reddit.com/r/signshop/comments/1k4gg7w/question_about_outdoor_durability_of_uv_printing/.json\" 2>/dev/null | python3 -c \"\nimport sys, json\ntry:\n    data = json.load(sys.stdin)\n    def extract(obj, depth=0):\n        if isinstance(obj, dict):\n            if 'body' in obj and obj.get('author') != '[deleted]':\n                print(f\\\"{'  '*depth}[{obj.get('author','?')}]: {obj['body'][:500]}\\\")\n            for v in obj.values():\n                extract(v, depth)\n        elif isinstance(obj, list):\n            for v in obj:\n                extract(v, depth)\n    extract(data)\nexcept:\n    print('parse failed')\n\" | head -80\n"
}
```

### 🤖 Assistant — 2026-07-29T17:45:18Z

**Tool call: terminal**

```json
{
  "command": "\ncurl -s -A \"Mozilla/5.0\" \"https://www.eufymake.com/blogs/maintenance-guides/how-long-does-uv-printing-last\" > /tmp/eufy_lifespan.html 2>&1; wc -c /tmp/eufy_lifespan.html\n"
}
```

### 🤖 Assistant — 2026-07-29T17:45:26Z

**Tool call: terminal**

```json
{
  "command": "\npython3 -c \"\nimport re\nwith open('/tmp/eufy_lifespan.html','r',encoding='utf-8',errors='ignore') as f:\n    html = f.read()\n# Extract text-ish content\nhtml = re.sub(r'<script[^>]*>.
