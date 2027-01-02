---
type: Fact
title: Error Fixing Guide — Abacus ChatLLM session, 2025-12-21
source: abacus | session
description: Error Fixing Guide — Abacus ChatLLM session, 2025-12-21
source: abacus | session: abacus:822cab07f | date: 2025-12-21 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm
resource: agentmemory://memory/mem_myd4tqds_554a5db06547
tags: ["abacus", "conversation", "chatllm", "abacus-session:822cab07f", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:12:51.537Z
source: agentmemory
strength: 7
---
# Content

Error Fixing Guide — Abacus ChatLLM session, 2025-12-21
source: abacus | session: abacus:822cab07f | date: 2025-12-21 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1
raw: ~/data/abacus-export/raw/822cab07f.json | transcript: /home/davec/data/abacus-export/normalized/markdown/822cab07f.md
record-sha256: 9818d8f3 23dc9342 40548a9c 60c4d2d1 76831912 475cc6bd 3cff156b 09d65fe6 | content-sha256: c568d256 62cd99f7 e6280130 27c4c506 dd89c0c6 2f6c0122 bcc5ff64 36b0be51
USER [2025-12-21 23:12:10]: How to fix this error?

ASSISTANT [2025-12-21 23:12:22]: The dialog says:

> Error uploading to print host: Connect storage quota exceeded

This is coming from your print host (e.g., PrusaLink/PrusaConnect/OctoPrint/etc.), not from PrusaSlicer itself. The printer/host is out of allowed storage or quota, so the upload is refused.

Try this:

### 1. Free space on the print host
On whatever you’re uploading to (PrusaLink, PrusaConnect, OctoPrint, Duet, etc.):

1. Open its web interface in a browser.
2. Delete:
   - Old G‑code files
   - Old project files / uploads
   - Any unused logs or timelapse videos if your host stores them
3. Empty any “trash”/“deleted” folders if present.

Then try uploading again from PrusaSlicer.

### 2. Check host storage/quota settings
Depending on your host:

- **PrusaConnect / PrusaLink**
  - Log into [PrusaConnect](https://connect.prusa3d.com/) in your browser.
  - Check the printer’s storage usage; if you’re at or near the limit, delete files or upgrade the quota (if applicable).
- **OctoPrint or other local host**
  - Check the SD card / internal storage usage on the Raspberry Pi or controller board.
  - If the disk is almost full, delete files or move logs/timelapses off the device.

### 3. Workaround: Save G‑code locally then copy manually
Until the quota issue is solved, you can:

1. In PrusaSlicer, instead of “Upload and print”, choose “Export G‑code”.
2. Save the file locally.
3. Upload it manually through the host’s web UI (it may give a clearer quota/space error there too).

### 4. If it still fails
If you’ve deleted files and it still says “quota exceeded”:

- Restart the print host (PrusaLink box, OctoPrint Pi, etc.) so it refreshes free-space info.
- Confirm:
  - What printer/host you are using (MK4 with PrusaLink, Mini, OctoPrint, etc.)
  - Whether you’re using PrusaConnect cloud or a direct IP connection

If you tell me which printer/host you’re using and how you connect from PrusaSlicer, I can give you host‑specific steps.

USER [2025-12-21 23:13:16]: I show 28.75 GB free

ASSISTANT [2025-12-21 23:13:27]: If you really have ~28.75 GB free on the host but PrusaSlicer still says “Connect storage quota exceeded”, it’s almost certainly a **quota / limit in the service**, not raw disk space.

Below are the most likely cases and what to try for each. Skim to the one that matches how you’re connected.

---

### 1. If you’re using **PrusaConnect (cloud)**

PrusaConnect has its **own storage quota per account/printer**, independent of free space on the printer or SD card. You can have plenty of disk space but still hit the Connect quota.

1. Log in to [PrusaConnect](https://connect.prusa3d.com/) in a browser.
2. Go to your printer → look for:
   - Storage usage / quota bar
   - Any banner or tooltip about “storage quota exceeded” or “limit reached”.
3. Delete files from Connect:
   - Old G‑code jobs
   - Old project files / uploads
   - Any timelapse/video files stored there
4. Try another upload from PrusaSlicer.

If the quota bar looks wrong (e.g., mostly empty but still erroring), try:

- Log out and back into PrusaConnect.
- Remove the printer from PrusaConnect and re‑add it (this forces a resync of metadata).

---

### 2. If you’re using **PrusaLink (direct to printer)**

PrusaLink talks to local storage on the printer (USB / internal). A few things to check:

1. **Verify free space from the printer’s own UI**
   - On the printer or its web interface, check the reported free space.
   - Sometimes the OS shows 28 GB free, but the *partition or mount* where G‑code is stored is smaller or full.

2. **Delete directly from the printer/PrusaLink UI**
   - Open the PrusaLink web page (printer’s IP).
   - Delete older G‑code files from there and retry.

3. **Restart the printer**
   - Power‑cycle the printer so PrusaLink refreshes disk usage information.

---

### 3. If you’re using **OctoPrint / other print server**

Even with 28 GB free disk, OctoPrint can show quota exceeded if:

- A **user quota plugin** is enabled, or  
- The **uploads folder** is on a different partition than you checked.

Steps:

1. In OctoPrint web UI, check:
   - `Settings → Folders` to see where uploads are stored.
   - `System → Disk space` (or the little disk icon in the status bar).
2. Remove old:
   - G‑code files
   - Timelapse videos (`~/octoprint/timelapse/`)
   - Large logs.
3. If you have any “quota” or “storage” plugins installed, temporarily disable them and restart OctoPrint.

---

### 4. Things to try in PrusaSlicer itself

Sometimes the connector gets stuck:

1. In PrusaSlicer:
   - `Printer Settings → Output options → Print host upload`
   - Remove the host, apply, then add it again (re‑enter API key / token).
2. Confirm that:
   - You’re connecting to the **correct host** (no old hostname/IP leftover).
   - The “Print host type” matches what you’re actually using (PrusaLink/Connect vs OctoPrint).

---

### 5. Quick diagnostic that can narrow it down

Answer these and I can give exact click‑by‑click steps:

1. Which printer and firmware? (e.g., MK4 with PrusaLink, MINI+, MK3S + OctoPrint, etc.)
2. In PrusaSlicer, under `Printer Settings → General → Firmware`, what is selected?
3. Under `Printer Settings → Output options`:
   - Is “PrusaConnect” ticked, or are you using “Upload to print host” with a URL/IP?

Once I know which combo you’re on, I can point you at the exact place where that “quota” is enforced and how to clear or work around it.
