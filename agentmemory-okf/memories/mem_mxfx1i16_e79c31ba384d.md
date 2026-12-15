---
type: Fact
title: # View auto-measured focal length in xTool Studio

source: hermes
session_id: lo
description: # View auto-measured focal length in xTool Studio

source: hermes
session_id: local-5d2e621e09291e5a364da1afc5c4d5097585fc7910b4a2c716b7bc8150d1bc8e
resource: hermes://session/local-5d2e621e09291e5a36
resource: agentmemory://memory/mem_mxfx1i16_e79c31ba384d
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Equipment/P3"]
timestamp: 2026-12-09T09:18:35.823Z
source: agentmemory
strength: 7
---
# Content

# View auto-measured focal length in xTool Studio

source: hermes
session_id: local-5d2e621e09291e5a364da1afc5c4d5097585fc7910b4a2c716b7bc8150d1bc8e
resource: hermes://session/local-5d2e621e09291e5a364da1afc5c4d5097585fc7910b4a2c716b7bc8150d1bc8e

# Conversation

- **Session ID:** `local-5d2e621e09291e5a364da1afc5c4d5097585fc7910b4a2c716b7bc8150d1bc8e`
- **Source:** local
- **Model:** kilo-auto/frontier
- **Started:** 2026-12-05T18:28:28Z
- **Ended:** 2026-12-09T08:45:53Z
- **Messages:** 12
- **CWD:** `/Volumes/projects/Equipment/P3`
- **Tokens:** 18 in / 449 out

---

### 👤 User — 2026-12-05T18:29:43Z

How can I see the measured focal length from the auto measure of the object in xtool studio?

### 🤖 Assistant — 2026-12-05T18:29:54Z

**Tool call: web_search**

```json
{
  "query": "xTool Studio auto measure object show measured focal distance height where"
}
```

### 🤖 Assistant — 2026-12-05T18:29:58Z

**Tool call: web_search**

```json
{
  "query": "xTool P3 xTool studio auto measure measured value height display"
}
```

### 🤖 Assistant — 2026-12-05T18:30:06Z

**Tool call: web_extract**

```json
{
  "urls": [
    "https://support.xtool.com/article/2747",
    "https://support.xtool.com/article/2629",
    "https://support.xtool.com/article/2563"
  ],
  "char_limit": 24000
}
```

### 🤖 Assistant — 2026-12-05T18:30:10Z

**Tool call: browser_exec**

```json
{
  "code": "# Check xTool’s P3 measurement instructions\nnew_tab('https://support.xtool.com/article/2747')\nwait_for_load()\nprint(js('document.body.innerText'))"
}
```

### 🤖 Assistant — 2026-12-05T18:30:17Z

**Tool call: web_search**

```json
{
  "query": "\"P3\" \"xTool Studio\" \"distance\" \"manual\" measure height value"
}
```

### 🤖 Assistant — 2026-12-05T18:30:23Z

On the **P3**, xTool Studio calls the reading **distance**, rather than focal length.

To see a numerical reading, try this:

1. Turn **Auto mode off** using the toggle on the right side of the canvas or under **Device settings**.
2. Select **Lifting Platform** processing.
3. Use the distance-measurement control and place the measurement point on a flat, solid part of the object.
4. After measuring, look for the value in the **Distance** field.

That gives you a **new measurement**; I couldn’t verify that Studio exposes the previous measurement taken automatically in Auto mode. The distance value is also not necessarily the object’s thickness or the lens’s optical focal length.

Sources: [xTool P3 Auto Mode FAQ](https://support.xtool.com/article/2747) · [xTool’s distance-measurement check](https://reddit.com/r/xToolOfficial/comments/1v66jum/faq_how_to_fix_air_nozzle_hitting_the_material_on/)
