---
type: Fact
title: # Activate menu item via 3Dconnexion forum

source: hermes
session_id: local-fc3
description: # Activate menu item via 3Dconnexion forum

source: hermes
session_id: local-fc3a72237f95f21021401d02b92a75ad2076894e21947102c3afcde2af2441f7
resource: hermes://session/local-fc3a72237f95f21021401d02b
resource: agentmemory://memory/mem_mxirxg44_b5b8acd9e879
tags: ["okf", "okf-hermes", "hermes", "/Volumes/www"]
timestamp: 2026-12-11T09:18:45.705Z
source: agentmemory
strength: 7
---
# Content

# Activate menu item via 3Dconnexion forum

source: hermes
session_id: local-fc3a72237f95f21021401d02b92a75ad2076894e21947102c3afcde2af2441f7
resource: hermes://session/local-fc3a72237f95f21021401d02b92a75ad2076894e21947102c3afcde2af2441f7

# Conversation

- **Session ID:** `local-fc3a72237f95f21021401d02b92a75ad2076894e21947102c3afcde2af2441f7`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-09T10:23:02Z
- **Ended:** 2026-12-10T14:57:33Z
- **Messages:** 20
- **CWD:** `/Volumes/www`
- **Tokens:** 186568 in / 4194 out

---

### 👤 User — 2026-12-09T10:23:04Z

@url:`https://forum.3dconnexion.com/search.php?keywords=menu+item` How do I activate a menu item?

--- Context Warnings ---
- @url:`https://forum.3dconnexion.com/search.php?keywords=menu+item`: Brave Search (Free) is a search-only backend and cannot extract URL content. Set web.extract_backend to firecrawl, tavily, keenable, exa, or parallel.

### 🤖 Assistant — 2026-12-09T10:23:22Z

**Tool call: browser_exec**

```json
{
  "code": "# Opening the 3Dconnexion forum search page\nnew_tab(\"https://forum.3dconnexion.com/search.php?keywords=menu+item\")\nwait_for_load()\nprint(page_info())\nprint(js(\"document.body.innerText.slice(0, 3000)\"))\n",
  "session": "3dconnexion-forum"
}
```

### 🤖 Assistant — 2026-12-09T10:23:31Z

**Tool call: browser_exec**

```json
{
  "code": "# Waiting out the Cloudflare check\nimport time\nfor i in range(6):\n    time.sleep(5)\n    t = js(\"document.title\")\n    if \"moment\" not in t.lower():\n        break\nprint(js(\"document.title\"))\nprint(js(\"document.body.innerText.slice(0, 4000)\"))\n",
  "session": "3dconnexion-forum"
}
```

### 🤖 Assistant — 2026-12-09T10:24:11Z

**Tool call: web_search**

```json
{
  "query": "3Dconnexion radial menu assign button \"menu\" 3DxWare settings",
  "limit": 5
}
```

### 🤖 Assistant — 2026-12-09T10:24:41Z

The forum search page lists 65 matches for "menu item" across mixed topics, so there's no single canonical answer there. Here's the practical answer for 3Dconnexion devices (SpaceMouse / CadMouse), which is what those threads converge on:

## In the GUI (3Dconnexion Settings)

1. Open **3Dconnexion Home → Settings** and select your device.
2. Go to the **Buttons** panel. The active application's name is shown at the top, so assignments apply per app.
3. Click the **>** arrow to the right of the button field you want to change. A flyout window opens with command categories (3Dconnexion commands, application commands, Macro/Radial Menu).
4. Browse or search the category, and **click the command** you want. It's assigned immediately and takes effect while that app is focused.
5. To put a menu on a button, expand **Macro/Radial Menu → New Radial Menu**, choose 4 or 8 sections, then assign a command to each section and save. It's auto-assigned to the button you opened it from.

## Activating a menu item

- **Radial menu:** press the button mapped to it, then nudge the cap (or move the mouse) toward the section and release/click. The section under the highlight is what fires.
- **On-screen LCD/keyboard menus (SpacePilot Pro, SpaceMouse Enterprise):** press the menu key, rotate the cap to scroll, press to select.
- **Hardware menu keys** (`V3DK_MENU_1`, `V3DK_MENU_2`, `V3DK_MENU_3`) are just button inputs that default to opening a radial menu.

## If the menu item won't activate

That's the most common complaint in those threads, and it's usually a mapping conflict:

- **XML overrides beat the GUI.** In `%appdata%/3Dconnexion/3DxWare/Cfg` (Windows) or `~/Library/Preferences/3Dconnexion/3DxWare/Cfg` (macOS), a `<ButtonBank Global="true">` or `Default="true"` entry silently overrides whatever you set in the GUI. Edit the `<Input><ActionID>V3DK_MENU_1</ActionID></Input><Output><ActionID>…</ActionID></Output>` pair to point at the radial menu (or a `KB_*` key like `KB_Esc`) you actually want.
- **Global mapping wins over app-specific mapping.** If you remap globally, the app-specific assignments are ignored.
- Driver updates overwrite `Cfg` files, so keep a copy of your edits.

If you tell me which device and OS you're on (and whether the menu is a radial menu, the LCD menu, or a menu inside an app like Photoshop/
