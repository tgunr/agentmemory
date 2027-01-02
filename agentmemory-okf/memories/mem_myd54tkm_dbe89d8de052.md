---
type: Fact
title: Export Telegram Threads MacOS — Abacus ChatLLM session, 2026-02-21
source: abacu
description: Export Telegram Threads MacOS — Abacus ChatLLM session, 2026-02-21
source: abacus | session: abacus:83695e836 | date: 2026-02-21 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd54tkm_dbe89d8de052
tags: ["abacus", "conversation", "chatllm", "abacus-session:83695e836", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:21:28.659Z
source: agentmemory
strength: 7
---
# Content

Export Telegram Threads MacOS — Abacus ChatLLM session, 2026-02-21
source: abacus | session: abacus:83695e836 | date: 2026-02-21 | messages: 4
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/83695e836.json | transcript: /home/davec/data/abacus-export/normalized/markdown/83695e836.md
record-sha256: 28f7ea6c 80c0d298 854a2374 78f99d7a 5cfc968b 6a177fe5 9224d0ed ce60e23f | content-sha256: 54cfbb1f b1408ef9 6ab591d0 f8424e8b a2bb6dbc 546f648e ebaa2e8a cad85b6c
USER [2026-02-21 17:03:15]: In telegram on macOS, how can I export an entire thread of a conversation? Where are the messages store?

ASSISTANT [2026-02-21 17:03:36]: ### Exporting a specific thread/conversation in Telegram on macOS

Telegram doesn’t have a “one‑click export this single thread” button in the Mac app itself, but you *can* export chats using the official Telegram Desktop app. On macOS, there are actually two different apps:

- **Telegram** (from App Store, the “native” macOS app)
- **Telegram Desktop** (from [desktop.telegram.org](https://desktop.telegram.org/))

The **export function is in Telegram Desktop**, not the App Store macOS app. So first make sure you’re using / install:

> [Telegram Desktop](https://desktop.telegram.org/)

Once you have that:

1. **Open Telegram Desktop** and log in.
2. In the **chat list**, right‑click (or two‑finger click) the **chat you want to export** (this can be a 1:1 chat, group, or channel).
3. Choose **“Export chat history”** (wording may be “Export chat history” / “Export chat history…” depending on version).
4. In the dialog:
   - Select **what to include**:  
     - Messages  
     - Photos  
     - Videos  
     - Voice messages / files, etc.  
   - Optionally set a **date range** (e.g., from the beginning to now).
   - Choose **export format**, typically:
     - HTML (nice for browsing in a browser)
     - JSON (for programmatic use)
5. Click **Export**.
6. When it finishes, click **Show in Finder** to see the folder where the export was saved. It will contain:
   - `messages.html` (or similar)
   - `photos`, `videos`, etc. as subfolders if you included media.

That effectively exports that entire “thread” (i.e., that chat).

> If you only see “Export Telegram data” without per‑chat export, you may need to:
> - Use the *Telegram Desktop* build (not the Mac Store app), and  
> - Make sure it’s updated to a recent version.

---

### Where Telegram messages are stored on macOS

Telegram is **cloud‑based**, so your full message history lives primarily on Telegram’s servers. The macOS app stores only a **local cache** of messages and media for quick access.

That local cache is **not** in a nice readable text file; it’s a database plus media files.

Depending on which app you’re using, storage paths differ:

#### 1. Telegram Desktop (from desktop.telegram.org)

Typical locations (your username will differ):

- Config & data folder (sandboxed in user Library):

  ```text
  ~/Library/Application Support/Telegram Desktop/
  ```

  Inside you’ll see things like:

  - `tdata/` – encrypted profile/data storage, includes message database, keys, etc.
  - `D877F783D5D3EF8C` and similar – internal data directories
  - `user_data/`, `emoji`, etc.

Media cache is within `tdata` as well, but file names are not self‑explanatory.

#### 2. Telegram (Mac App Store version)

Sandboxed under the application container, e.g.:

```text
~/Library/Containers/ru.keepcoder.Telegram/
~/Library/Containers/ru.keepcoder.Telegram/Data/Library/Application Support/Telegram/
~/Library/Containers/ru.keepcoder.Telegram/Data/Library/Caches/
```

(If you installed a version with a slightly different bundle id, the `ru.keepcoder.Telegram` bit may differ, but it will be under `~/Library/Containers/`.)

Again, messages are in internal databases; media cached under `Caches` or `Application Support`.

---

### Key points / limitations

- **You cannot simply copy a “messages file”** and read it like a log—Telegram encrypts/structures its local data.
- **Export is the intended way** to get a readable copy of a chat.
- Local storage is mostly a **cache**; deleting the app does **not** delete the chat from Telegram’s servers.
- If you want to back up *only one thread*, use the **per‑chat “Export chat history”** in Telegram Desktop as described above.

---

If you tell me which exact app you’re running (Telegram from App Store vs Telegram Desktop, and approximate version), I can give more exact, app‑specific click‑by‑click steps.

USER [2026-02-21 17:06:15]: I only see "Archive" using right click

ASSISTANT [2026-02-21 17:06:21]: It sounds like you are using the **native macOS version** of Telegram (the one often downloaded from the Mac App Store), which is built specifically for macOS but unfortunately **does not include the chat export feature**.

To export a thread, you must use the **Telegram Desktop** version. Even though they look similar, they are different apps with different feature sets.

### How to get the Export option

1.  **Download Telegram Desktop**: Go to [desktop.telegram.org](https://desktop.telegram.org/) and download the "Telegram for Windows/Mac/Linux" version.
2.  **Log In**: Open this new app and scan the QR code with your phone to sync your messages.
3.  **Find the Export Option**:
    *   Open the specific chat or group you want to export.
    *   Click the **three dots (⋮)** in the top right corner of the chat window.
    *   Select **Export chat history**.
    *   (Alternatively, you can still right-click the chat in the left-hand sidebar, and "Export chat history" should now appear in that menu alongside "Archive").

### Why you only see "Archive" right now
The native macOS app (the one you are likely using) is designed to be lightweight and follow Apple's design guidelines strictly, but it lacks the advanced data management tools found in the "Desktop" (multi-platform) version. 

### Where the messages are stored (Technical Path)
Since you are likely using the App Store version, your local cached data is hidden deep in a sandboxed folder. You can find it here:

`~/Library/Containers/ru.keepcoder.Telegram/Data/Library/Application Support/Telegram/`

**Note:** Even if you find this folder, the messages are stored in an encrypted database file (usually `map0`, `map1`, etc., or within a `db` folder). You cannot open these with a text editor to read your messages; the only way to get a readable format (like HTML or JSON) is to use the **Export** tool in the Telegram Desktop app mentioned above.
