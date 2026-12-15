---
type: Fact
title: # I want to create an app, a shortcut, or…

source: hermes
session_id: local-d9a
description: # I want to create an app, a shortcut, or…

source: hermes
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
resource: hermes://session/local-d9aa9f5d400501c27f376ba20
resource: agentmemory://memory/mem_mx1mmp01_53502a3a2fc2
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design"]
timestamp: 2026-11-29T09:18:23.404Z
source: agentmemory
strength: 7
---
# Content

# I want to create an app, a shortcut, or…

source: hermes
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
resource: hermes://session/local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40

# Conversation

- **Session ID:** `local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40`
- **Source:** local
- **Model:** anthropic/claude-opus-4.6
- **Started:** 2026-11-27T17:58:51Z
- **Ended:** 2026-11-27T23:56:11Z
- **Messages:** 447
- **CWD:** `/Users/davec/Library/Mobile Documents/com~apple~CloudDocs/3CL/design`
- **Tokens:** 192 in / 58486 out
- **Est. cost:** $13.5535

---

### 👤 User — 2026-11-27T17:58:53Z

I want to create an app, a shortcut, or something that I can use with voice control to have a selected item in the Finder move to a different folder that I specify. Namely I am looking at the files in the folder /Volumes/design/Laser/Panels/DXF and I want the files moved into a category I speak into /Volumes/design/Laser/Panels/Categories. How can this best be done on macOS?

### 👤 User — 2026-11-27T17:58:53Z

I want to create an app, a shortcut, or something that I can use with voice control to have a selected item in the Finder move to a different folder that I specify. Namely I am looking at the files in the folder /Volumes/design/Laser/Panels/DXF and I want the files moved into a category I speak into /Volumes/design/Laser/Panels/Categories. How can this best be done on macOS?

### 🤖 Assistant — 2026-11-27T17:59:19Z

<details><summary>Reasoning</summary>

The user wants a voice-controlled way to move files from one Finder folder to another, specifically categorizing DXF files. Let me think about the best macOS approaches:

1. **Siri Shortcuts** - Can create a Shortcut that moves selected Finder items, but voice activation via Siri is limited for custom shortcuts with parameters
2. **macOS Voice Control** - Built-in accessibility feature that can trigger custom commands
3. **Automator + Voice Control** - Create an Automator action triggered by voice
4. **Apple Shortcut with voice** - You can invoke Shortcuts by saying "Hey Siri, [shortcut name]"
I'm weighing a Shortcuts workflow that grabs the selected Finder files, asks for a category by voice, and moves them into the categories folder. I'm also considering an AppleScript route through Voice Control, and a Siri Shortcut triggered by "categorize panel," though Siri's handling of that may be unreliable.

I'm comparing the remaining options: a Voice Control custom command that runs a script or Shortcut, which would be reliable but needs Voice Control always on, and an Automator Quick Action with a keyboard shortcut triggered by voice. I'm leaning toward a Shortcuts workflow paired with Siri, and I'm considering building it out, starting with how it gets the selected Finder items.

I'm laying out how a Shortcut could handle the rest: it would take the selected Finder files, accept a category name by text or dictation, create the folder if it's missing, and move the files. I'm also considering whether this could be built as an AppleScript that responds to several triggers, and I'm going to settle on the approach and start building it.



</details>

The cleanest approach is an **Apple Shortcut** — it gets Siri voice activation for free ("Hey Siri, categorize panel"), works with dictation for the category name, and handles the file move natively. Here's what I'd build:

**Shortcut: "Categorize Panel"**
1. Get selected items in Finder
2. Prompt for a category name (dictation works in the input field, or Siri can pass it)
3. Create the category subfolder under `Categories/` if it doesn't exist
4. Move the selected file(s) there

The Shortcut can't be fully built programmatically from here (Shortcuts doesn't have a scriptable creation API), but I can build it two ways:

1. **As an AppleScript service/Quick Action** — fully automatable from here, triggerable via Voice Control custom command or keyboard shortcut
2. **Walk you through the Shortcut** — 5 actions, takes ~2 minutes to click together

Want me to go with the **AppleScript Quick Action** route? That gives you:
- **Voice Control**: say "categorize panel" and it runs (Voice Control custom command
