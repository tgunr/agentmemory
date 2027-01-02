---
type: Fact
title: Fixing macOS mxmouse Button 6 — Abacus ChatLLM session, 2026-02-24
source: abacu
description: Fixing macOS mxmouse Button 6 — Abacus ChatLLM session, 2026-02-24
source: abacus | session: abacus:f7d809c20 | date: 2026-02-24 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd55n1z_4b52b60038ac
tags: ["abacus", "conversation", "chatllm", "abacus-session:f7d809c20", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:22:07.282Z
source: agentmemory
strength: 7
---
# Content

Fixing macOS mxmouse Button 6 — Abacus ChatLLM session, 2026-02-24
source: abacus | session: abacus:f7d809c20 | date: 2026-02-24 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/f7d809c20.json | transcript: /home/davec/data/abacus-export/normalized/markdown/f7d809c20.md
record-sha256: de598798 1ed6dcd2 ee8ccb69 31d33b71 2254b0cc 876f4cd7 e71da923 04e089e7 | content-sha256: e96d2d9e 8d400a1d 32985a7e a95d1c2a ba412eb9 0e284699 59fcc543 f4133595
USER [2026-02-24 19:39:01]: In macOS I have a mxmouse and clicking button 6 is performing action I do not want. I am using bettertouchtool and programmed button 6 to execute cmd-option-8 to zoom but instead  it looks like it is switching applications.

ASSISTANT [2026-02-24 19:39:41]: It sounds like you are experiencing a conflict between **BetterTouchTool (BTT)** and the default Logitech software (Logi Options+ or Logitech Options). On the MX Master series, "Button 6" is typically the **Gesture Button** (the thumb rest button) or the **Mode Shift** button, both of which are often hard-coded or prioritized by Logitech's own drivers to perform "App Exposure" or "Switch Applications."

When Logitech's software is running, it often intercepts the button press before BetterTouchTool can process your custom `Cmd-Option-8` shortcut. Here is how you can troubleshoot and fix this:

#### 1. Check for Logi Options+ Conflicts
If you have **Logi Options+** or **Logitech Options** installed, it is likely overriding BTT.
*   Open **Logi Options+**.
*   Select your MX mouse.
*   Locate the button you are trying to use (Button 6).
*   Change its setting to **"None"** or **"Unassigned"**. This "releases" the button so that macOS (and subsequently BetterTouchTool) can see the raw click and apply your custom shortcut.
*   Alternatively, you can set the button to "Keyboard Shortcut" directly within Logi Options+ and record `Cmd-Option-8` there, which might be more reliable than using BTT as a middleman for this specific device.

#### 2. Verify BetterTouchTool Settings
If you prefer to keep the logic in BTT, ensure the button is being recognized correctly:
*   In BTT, go to the **"Mouse Buttons"** section.
*   Click **"Add New Button Configuration"**.
*   Click the "Click to record" area and press Button 6 on your mouse.
*   If BTT records it as something like "Mission Control" or "App Switcher" instead of a button number, it means the Logitech driver is sending a complex command rather than a simple click.
*   Ensure that "Generic Mouse Buttons" are enabled in BTT settings.

#### 3. System Permissions
Sometimes macOS updates reset the accessibility permissions required for BTT to intercept hardware events.
*   Go to **System Settings > Privacy & Security > Accessibility**.
*   Remove BetterTouchTool from the list (using the minus button) and then add it back manually. This often fixes "ghost" behaviors where the OS ignores BTT's overrides.

#### 4. Disable "App Switcher" in macOS Shortcuts
If the button is triggering a native macOS feature regardless of the mouse software:
*   Go to **System Settings > Keyboard > Keyboard Shortcuts**.
*   Check under **Mission Control** or **Keyboard** to see if a shortcut is assigned to a mouse button that matches your "switching applications" behavior.

If you find that Logi Options+ is still being stubborn, many users find that completely quitting the Logitech background processes allows BetterTouchTool to have full control over every button on the MX Master. For more advanced troubleshooting, you can refer to the [Logitech Support](https://support.logi.com) or the [BetterTouchTool Community](https://community.folivora.ai/).

USER [2026-02-24 19:44:02]: No shortcuts in system settings, trying to click on new button in BTT the button 6 switches app before any recording, I removed all Logitech options

ASSISTANT [2026-02-24 19:44:16]: If you have removed the Logitech software but the button is still switching apps, it is likely because the **Logi Options Daemon** is still running in the background or the mouse has "onboard" settings that are sending a complex command (like a three-finger swipe or a specific Mission Control shortcut) rather than a standard mouse click.

BetterTouchTool (BTT) cannot record the button because the OS is intercepting the "App Switch" command before it reaches BTT's recording interface. Here is how to force macOS to release that button:

#### 1. Kill the Hidden Logitech Processes
Even if you deleted the app, the background "Daemon" often stays active until a manual kill or a specific library cleanup.
*   Open **Activity Monitor** (Cmd + Space, type "Activity Monitor").
*   Search for `Logi` or `Daemon`.
*   If you see `Logi Options Daemon` or `logioptionsplus_agent`, select them and click the **X** at the top to **Force Quit**.
*   Once these are dead, try recording the button in BTT again.

#### 2. Check for "Smart Zoom" or "Mission Control" in System Settings
macOS sometimes maps certain mouse inputs to gestures automatically.
*   Go to **System Settings > Mouse > More Gestures**.
*   Ensure **Mission Control** and **App Exposé** are turned **OFF**. If these are on, macOS will interpret Button 6 as a gesture and trigger the app switcher before BTT can see it.

#### 3. Use the "Generic Buttons" workaround in BTT
If BTT still won't record it, you can try to manually tell BTT to look for it:
*   In BTT, go to **Settings > Mouse Support**.
*   Check the box for **"Support for generic mouse buttons"**.
*   Restart BTT.
*   Try to add the button again. If it still switches apps, it means the mouse is sending a **Keyboard Shortcut** (like `Ctrl + Up Arrow`) instead of a mouse click.

#### 4. The "Karabiner-Elements" Solution (Highly Recommended)
If the button is hard-coded to act like a keyboard command (common for the MX Master thumb button), BTT may never "see" it as a mouse button. [Karabiner-Elements](https://karabiner-elements.pqrs.org/) is a lower-level tool that can see exactly what that button is sending.
*   Install Karabiner-Elements.
*   Open **EventViewer** (included with Karabiner).
*   Press Button 6. It will show you exactly what macOS "sees" (e.g., `left_command` or `mission_control`).
*   You can then use Karabiner to remap that specific signal to `Cmd-Option-8`.

#### 5. Clean up the Library Folders
If you want to ensure all Logitech interference is gone, delete these folders and restart:
*   `~/Library/Application Support/Logitech`
*   `/Library/Application Support/Logitech`
*   `~/Library/LaunchAgents/com.logic.options.plist` (or similar)

**Summary:** The reason BTT isn't recording is that the button isn't sending a "Click"; it's sending a "Command." You must either stop the background process sending that command or use a tool like Karabiner to intercept the command itself. For more details on this specific conflict, you can check the [Apple Community threads](https://discussions.apple.com/thread/251164485) regarding MX Master behavior.
