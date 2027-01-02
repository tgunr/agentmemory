---
type: Fact
title: Snapmaker 2 A350 Connectivity — Abacus ChatLLM session, 2026-04-05
source: abacu
description: Snapmaker 2 A350 Connectivity — Abacus ChatLLM session, 2026-04-05
source: abacus | session: abacus:c6eabb35b | date: 2026-04-05 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd5cd27_4305077dfe0e
tags: ["abacus", "conversation", "chatllm", "abacus-session:c6eabb35b", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:27:19.358Z
source: agentmemory
strength: 7
---
# Content

Snapmaker 2 A350 Connectivity — Abacus ChatLLM session, 2026-04-05
source: abacus | session: abacus:c6eabb35b | date: 2026-04-05 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_3_INSTANT
raw: ~/data/abacus-export/raw/c6eabb35b.json | transcript: /home/davec/data/abacus-export/normalized/markdown/c6eabb35b.md
record-sha256: 1f2bf7c4 0e451006 f3a419c0 f8d7f31f 3105b49a b0126750 709bdfd2 eef92b94 | content-sha256: b0560165 c1091076 3d20d5c8 62a53813 b137f9e8 238b8ea0 0c5ba50a 62d5b4aa
USER [2026-04-05 15:11:54]: Is there any other way to connect to a Snapmaker 2 A350 other than using Luban wirelessly?

ASSISTANT [2026-04-05 15:12:15]: Yeah—Luban wireless isn’t your only option. You’ve got a few solid alternatives depending on what you’re trying to do:

### 1. USB (most direct + reliable)
- Connect your computer to the A350 via USB.
- Luban can still be used, just over USB instead of Wi-Fi.
- You can also use other G-code senders (like Pronterface, though Snapmaker isn’t officially supported everywhere).

### 2. USB Drive (offline workflow)
- Export your G-code file.
- Put it on a USB flash drive.
- Plug it into the Snapmaker and run it directly from the touchscreen.

### 3. Ethernet (if you add it)
- The A350 itself doesn’t natively support Ethernet, but some users use network bridges or Wi-Fi-to-Ethernet adapters to get a more stable “wired” network connection.
- Still ends up behaving like a network connection (used via Luban or API).

### 4. Serial / Terminal control
- You can connect over USB and talk directly using a serial terminal (like `screen`, `minicom`, or Pronterface).
- This gives you raw control via G-code commands.

### 5. Third-party integrations (limited)
- Not as open as something like Marlin/OctoPrint setups, but:
  - Some people hack together OctoPrint setups via USB.
  - API access is unofficial but exists (reverse-engineered).

### 6. Touchscreen (fully standalone)
- You don’t need a computer at all after setup.
- Load files via USB and control everything from the machine.

---

### Quick takeaway
If you want to avoid Luban wireless specifically:
- Best alternative: **USB cable**
- Most convenient offline: **USB drive**
- Most “advanced tinkering”: **OctoPrint via USB**

If you tell me your goal (remote control, automation, stability, etc.), I can suggest the cleanest setup 👍

USER [2026-04-05 15:12:48]: My Snapmaker is several feet away, and I would prefer to connect to it wirelessly but not using Luban.

ASSISTANT [2026-04-05 15:12:56]: Got it — you want **wireless control, but without Luban**. That’s doable, but Snapmaker doesn’t officially make it easy, so you’re looking at workarounds.

Here are your real options:

### ✅ Best practical option: OctoPrint (wireless via USB bridge)
- Plug a **Raspberry Pi (or similar mini PC)** into the Snapmaker via USB
- Run **OctoPrint** on the Pi
- Access it wirelessly from your browser

**Why this works well:**
- Fully wireless from your computer
- Much better UI/control than Luban
- Supports file upload, monitoring, plugins, etc.

**Caveat:**
- Snapmaker isn’t “officially supported,” but it works using a **Marlin-compatible profile**
- You may need a bit of config tweaking

---

### ✅ Alternative: Wi-Fi serial bridge (advanced / DIY)
- Use something like an **ESP32 or Wi-Fi serial adapter**
- Bridge Snapmaker’s USB serial to Wi-Fi

**Result:**
- You connect over network sockets instead of Luban

**Reality check:**
- More hacky
- Less stable than OctoPrint
- No nice UI unless you build one

---

### ✅ Semi-hidden option: Snapmaker network API
- The A350 exposes a **network interface over Wi-Fi**
- Luban uses it, but it’s not well documented

Some people:
- Reverse-engineer the protocol
- Send G-code over TCP

**Downside:**
- Not officially supported
- Can break with firmware updates
- Requires scripting

---

### 🚫 What you *can’t* really do
- Connect directly via standard Wi-Fi like a normal printer (no native open protocol)
- Use common wireless slicers (PrusaSlicer, Cura) directly over network without middleware

---

### 👍 Recommendation
If you want something that just works and feels clean:

→ **Go with OctoPrint + Raspberry Pi**

It basically gives you:
- Wireless uploads
- Remote control
- Webcam support
- No Luban dependency

---

If you want, I can walk you through a **Snapmaker-specific OctoPrint setup** (there are a couple quirks worth knowing).

USER [2026-04-05 15:14:39]: Give me some more information about the Snapmaker Network API, and has anyone done anything with that using open source?

ASSISTANT [2026-04-05 15:14:50]: Yeah — the Snapmaker “Network API” is real, but it’s **unofficial, undocumented, and kind of reverse-engineered by the community**. Still, people *have* done interesting stuff with it.

Here’s the breakdown:

---

## 🔌 What the Snapmaker Network API actually is

When your A350 is on Wi-Fi, it opens a **TCP socket server** (usually on port `8080` or similar).

- Luban connects to it over your LAN
- It sends **JSON messages**, not raw G-code
- The machine responds with status updates, progress, temps, etc.

So it’s more like:
- **JSON-over-TCP protocol**
- With commands like:
  - start job
  - upload file
  - get status
  - control movement

---

## 🧠 How it works (conceptually)

Instead of:
```
G28
G1 X10
```

You send something like:
```json
{
  "cmd": "gcode",
  "args": "G28"
}
```

Or for file upload:
```json
{
  "cmd": "upload",
  "file": "base64-encoded-gcode"
}
```

And the printer streams back status messages like:
```json
{
  "status": "printing",
  "progress": 42
}
```

---

## 🧪 Open-source / community projects

There’s no “official SDK,” but a few people have built stuff:

### 1. Reverse-engineered clients (GitHub)
Search terms:
- `snapmaker api`
- `snapmaker network protocol`
- `snapmaker luban reverse engineering`

What exists:
- Python scripts that:
  - connect via socket
  - send G-code wrapped in JSON
- Node.js experiments
- CLI tools for sending jobs

👉 These are usually small, not polished, but usable.

---

### 2. OctoPrint plugins (experimental)
Some attempts have been made to:
- Skip USB entirely
- Talk to Snapmaker over Wi-Fi

**Status:**
- Not very stable
- Most people fall back to USB + OctoPrint instead

---

### 3. Home Assistant integrations
A few hobbyists:
- Hook Snapmaker into Home Assistant
- Use the API for:
  - status monitoring
  - start/stop jobs

Again — very DIY.

---

### 4. Custom dashboards / web UIs
People have built:
- Minimal web apps that:
  - upload G-code
  - show progress
  - send commands

Usually using:
- Python (socket + JSON)
- Node.js

---

## ⚠️ Limitations / gotchas

- ❌ No official docs → you rely on sniffing Luban traffic
- ❌ Protocol can change with firmware updates
- ❌ File upload can be slow or finicky
- ❌ Error handling is inconsistent
- ❌ Not all machine features are exposed cleanly

---

## 🔍 How people figured it out

Typical method:
1. Run Luban
2. Capture traffic (Wireshark)
3. Observe:
   - TCP connection
   - JSON messages
4. Recreate commands manually

---

## 👍 When it’s worth using

Use the API if you want:
- Full custom automation
- Integration into your own software
- A lightweight wireless workflow without extra hardware

Avoid it if you want:
- Stability
- Plug-and-play setup

---

## 💡 Honest recommendation

- If your goal is **reliable wireless printing → OctoPrint wins**
- If your goal is **hacking / automation / building your own tools → API is fun and powerful**

---

If you want, I can give you a **working Python example that connects to a Snapmaker over Wi-Fi and sends commands** — that’s usually the easiest way to get started.

USER [2026-04-05 15:16:12]: I've been developing code since 1977, so I'm not timid.

ASSISTANT [2026-04-05 15:16:30]: Perfect 😄 — then you’ll probably *enjoy* this rabbit hole rather than fight it.

Here’s the deeper, nuts-and-bolts view of the Snapmaker network protocol and what people have actually managed to do with it.

---

## 🔬 Protocol basics (what you’ll actually hit)

- **Transport:** plain TCP
- **Port:** typically `8080` (older firmwares sometimes used `8899`)
- **Framing:** newline-delimited JSON (not HTTP, not WebSocket)
- **Encoding:** UTF-8 JSON messages

You open a socket and just start speaking JSON. No handshake beyond some initial status chatter.

---

## 🧱 Message structure

Most messages follow a loose pattern:

```json
{
  "event": "command",
  "data": {
    "cmd": "...",
    "args": { ... }
  }
}
```

…but in practice, you’ll also see flatter variants. The protocol isn’t rigid.

### Common command patterns

#### Send raw G-code
```json
{"cmd":"gcode","args":"G28"}
```

#### Start a print (from uploaded file)
```json
{"cmd":"start_print","args":{"filename":"test.gcode"}}
```

#### Upload file
- Chunked or full base64 depending on firmware
```json
{"cmd":"upload","args":{"name":"test.gcode","content":"<base64>"}}
```

#### Query status
```json
{"cmd":"status"}
```

---

## 📡 What comes back

The machine streams async updates like:

```json
{"event":"status","data":{"state":"idle"}}
{"event":"progress","data":{"percent":37}}
{"event":"temp","data":{"nozzle":200,"bed":60}}
```

You basically need:
- a **reader loop**
- a **dispatcher** for events

---

## 🧠 Quirks you’ll want to know upfront

- Messages are **not guaranteed 1:1 request/response**
- It’s **event-driven**, not RPC
- Some commands silently fail if state is wrong
- Uploading large files may require:
  - chunking
  - delays between

… [1470 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/c6eabb35b.md] …

tes
Scattered repos/documentation with:
- command catalogs
- observed message formats

---

## 🧩 Reverse engineering tips (you’ll appreciate these)

If you want full control:

1. Run Luban
2. Capture traffic:
   - `tcp.port == 8080`
3. Filter JSON streams
4. Look for:
   - file upload sequence
   - job start triggers
   - error responses

You’ll quickly notice:
- Some commands require specific ordering
- There’s hidden statefulness (e.g., “ready” vs “idle”)

---

## 🚀 What you can realistically build

With a few hours of work, you can have:

- ✅ Wireless G-code sender
- ✅ File uploader + auto-start
- ✅ Real-time status dashboard
- ✅ CLI like:
  ```
  snap send file.gcode
  snap start
  snap status
  ```

With more effort:

- ✅ Web UI rivaling Luban (lighter + faster)
- ✅ Automation hooks (print queues, scheduling)
- ✅ Integration into your own CAD/CAM pipeline

---

## ⚠️ Hard limitations

- No firmware-level guarantees
- No auth/security (LAN = trusted)
- Occasional protocol drift across updates
- Some machine functions are only partially exposed

---

## 💡 Straight take

You’re exactly the kind of person this API is “for,” even if unintentionally.

- If you want control → this is the cleanest *native wireless* path
- If you want reliability → Snapmaker never meant you to use this directly

---

If you want, I can map out:
- the **full file upload handshake (including chunking)**
- or a **clean architecture for a reusable client library**

That’s where it starts getting fun.
