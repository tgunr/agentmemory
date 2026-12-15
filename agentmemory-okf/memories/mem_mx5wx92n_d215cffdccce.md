---
type: Fact
title: # I have an xtool material with a QR code on it…

source: hermes
session_id: loc
description: # I have an xtool material with a QR code on it…

source: hermes
session_id: local-49bb986af2892b82c8d7bf1bb8776007b7f63c86a6f4f17e71764aea8cde8d0f
resource: hermes://session/local-49bb986af2892b82c8d
resource: agentmemory://memory/mem_mx5wx92n_d215cffdccce
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-02T09:17:36.675Z
source: agentmemory
strength: 7
---
# Content

# I have an xtool material with a QR code on it…

source: hermes
session_id: local-49bb986af2892b82c8d7bf1bb8776007b7f63c86a6f4f17e71764aea8cde8d0f
resource: hermes://session/local-49bb986af2892b82c8d7bf1bb8776007b7f63c86a6f4f17e71764aea8cde8d0f

# Conversation

- **Session ID:** `local-49bb986af2892b82c8d7bf1bb8776007b7f63c86a6f4f17e71764aea8cde8d0f`
- **Source:** local
- **Model:** ~anthropic/claude-haiku-latest
- **Started:** 2026-11-29T22:52:06Z
- **Ended:** 2026-12-01T13:55:45Z
- **Messages:** 4
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 12 in / 1273 out
- **Est. cost:** $0.0065

---

### 👤 User — 2026-11-29T22:52:07Z

I have an xtool material with a QR code on it, how do I get the app to load the material settings for a new project filee

### 🤖 Assistant — 2026-11-29T22:52:16Z

**Tool call: web_search**

```json
{
  "query": "xTool Studio scan QR code material settings load parameters new project",
  "limit": 5
}
```

### 🤖 Assistant — 2026-11-29T22:52:30Z

The QR code only works if your machine and xTool software support it. The steps are:

1. **Update the software.** Open xTool Studio (or XCS) and update it and the machine firmware. Scan support depends on the model and software version.
2. **Connect the machine** in xTool Studio so it's the active device.
3. **Create the new project** and import or draw your design.
4. **Open the material selector.** In the laser/process panel, click the material entry to open the material popup.
5. **Scan the code.** Place the material in the work area, then use the QR scan option. Depending on the model, the machine's camera reads the code. The tested power, speed, and pass values for that material and thickness load into the project.
6. **Confirm the settings** and run the job.

If the scan option isn't there or doesn't read the code, use one of these instead:

- **Search by name.** In the material popup, check Recently Used, My Materials, or Recommended, and search for the material name. Recommended entries carry tested settings for each machine model.
- **Enter the values by hand.** The same power, speed, and pass numbers are on the material's page on xtool.com. Type them into the parameters panel.

I didn't confirm the exact menu labels for your model, so treat the names above as approximate. If you tell me the machine (e.g., M1, M2, P2, S1) and your xTool Studio version, I can narrow the steps down. Check the xTool Support Center article "How to Set xTool Material Parameters" for the current screens.
