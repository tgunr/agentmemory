---
type: Fact
title: Configure Open-Notebook with Ollama — Abacus ChatLLM session, 2025-12-30
source:
description: Configure Open-Notebook with Ollama — Abacus ChatLLM session, 2025-12-30
source: abacus | session: abacus:8cf02d536 | date: 2025-12-30 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus
resource: agentmemory://memory/mem_myd4vh9f_ea43832f78a9
tags: ["abacus", "conversation", "chatllm", "abacus-session:8cf02d536", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:14:11.678Z
source: agentmemory
strength: 7
---
# Content

Configure Open-Notebook with Ollama — Abacus ChatLLM session, 2025-12-30
source: abacus | session: abacus:8cf02d536 | date: 2025-12-30 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1, CLAUDE_V4_5_SONNET
raw: ~/data/abacus-export/raw/8cf02d536.json | transcript: /home/davec/data/abacus-export/normalized/markdown/8cf02d536.md
record-sha256: 433a1a26 6c7bdf0c fabdbf7f ce79e5a1 af570742 90fd60dc 6299f395 b1eaefdb | content-sha256: 727ecde1 2330d60c ca013edb 8fc4ea99 5423974b 3a9d142a b2906670 96e8e8f4
USER [2025-12-30 13:50:34]: How configure open-notebook for use will ollama including embedding, TTS, STT

ASSISTANT [2025-12-30 13:50:53]: Here’s a concise, practical setup guide to use **Open Notebook** with **Ollama** for:

- chat / LLM inference  
- **embeddings**  
- **TTS (text to speech)**  
- **STT (speech to text)**  

I’ll assume you’re on macOS/Linux or WSL and comfortable with a terminal. If any part should be Windows‑only or more step‑by‑step, tell me your OS and I’ll tailor it.

---

### 1. Prerequisites

#### 1.1 Install & run Ollama

1. Install from [https://ollama.com](https://ollama.com).
2. After install, start the server:
   ```bash
   ollama serve
   ```
3. Pull the models you want:

   - General LLM:
     ```bash
     ollama pull llama3.1
     ```
   - Embeddings:
     ```bash
     ollama pull nomic-embed-text
     ```
   - (Optional) A TTS/STT‑helper model if you use an LLM for those tasks.

Ollama by default exposes an HTTP API at `http://localhost:11434`.

---

### 2. Configure Open Notebook to use Ollama as LLM

The specifics depend on the Open Notebook version, but generally:

1. Open the **settings / config** in Open Notebook:
   - Either a `settings.json`, `.env`, or a UI settings page.
2. Locate the **LLM / Provider** section and choose something like:
   - Provider: `Custom` or `Ollama`
   - API base / URL: `http://localhost:11434`
3. Set a default model, for example:

   ```jsonc
   // Example-style config snippet (adjust to your app format)
   {
     "llm": {
       "provider": "ollama",
       "base_url": "http://localhost:11434",
       "model": "llama3.1",
       "temperature": 0.3,
       "max_tokens": 2048
     }
   }
   ```

4. Restart Open Notebook (if required) so it reloads the config.

If you show me your current config file or a screenshot of the settings UI, I can give you exact fields to fill.

---

### 3. Configure Open Notebook embedding with Ollama

Ollama exposes embeddings via:

```http
POST /api/embeddings
{
  "model": "nomic-embed-text",
  "prompt": "your text"
}
```

In Open Notebook’s config, find the **Embeddings / Vector store** section and set it to use your Ollama embedding model.

Example configuration idea:

```jsonc
{
  "embeddings": {
    "provider": "ollama",
    "base_url": "http://localhost:11434",
    "model": "nomic-embed-text",
    "dimensions": 768   // match the embedding model you use
  },
  "vector_store": {
    "type": "local",    // or 'sqlite', 'chroma', etc. depending on Open Notebook
    "path": "./data/vectors"
  }
}
```

Then:

- Re‑index / re‑ingest documents in Open Notebook so it generates embeddings via Ollama.
- Test semantic search or RAG features and watch Ollama’s logs to confirm `/api/embeddings` is being hit.

---

### 4. TTS (Text‑to‑Speech)

Ollama itself does **not** provide native audio synthesis; you typically:

- Use Ollama as the **brain** (LLM), and  
- Use a separate **TTS engine** for actual audio.

Common open options:

- **Coqui TTS**, Piper, or **local Whisper TTS forks**
- System TTS (e.g., `say` on macOS) via command line
- A dedicated TTS service with an HTTP API

#### 4.1 Option A – Use Open Notebook’s built‑in TTS integration (if available)

Some builds of Open Notebook support:

- “Use system TTS” or
- A configurable TTS endpoint.

Check settings for “Text to Speech” or “Voice output”. Possible patterns:

```jsonc
{
  "tts": {
    "enabled": true,
    "provider": "system" // or "custom"
    // if custom:
    // "endpoint": "http://localhost:5002/tts"
  }
}
```

Then:

- Install and run your TTS server (e.g., Coqui TTS at `http://localhost:5002`).
- Configure endpoint + voice in Open Notebook.

#### 4.2 Option B – Use a local TTS script + hotkey

If Open Notebook doesn’t have direct TTS settings:

1. Create a small script that:
   - Reads text (stdin or arguments)
   - Calls your TTS engine (e.g. `say` on macOS or a CLI wrapper around Piper/Coqui)
2. Trigger the script manually or bind it to a hotkey/automation outside Open Notebook.

I can give you a concrete script for your OS and engine once you tell me what you prefer.

---

### 5. STT (Speech‑to‑Text)

Here, **Whisper** (or Whisper‑compatible) is the usual solution; again, Ollama alone doesn’t do raw audio decoding.

#### 5.1 Install Whisper (CLI or server)

Common options:

- **OpenAI Whisper (CLI)** via `pip`:
  ```bash
  pip install -U openai-whisper
  ```
  Usage:
  ```bash
  whisper audio.wav --model medium --language en
  ```

- Or a **Whisper HTTP server** (e.g., faster‑whisper or whisper.cpp server) so Open Notebook can call it as an API:
  ```bash
  # Example; depends on the project you choose
  whisper-server --host 0.0.0.0 --port 9000
  ```

#### 5.2 Connect STT to Open Notebook

If Open Notebook supports STT / microphone:

- Look for a “Speech‑to‑Text” or “Voice input” section in settings.
- Options might include:
  - System STT
  - A custom STT endpoint (HTTP)

Example config idea:

```jsonc
{
  "stt": {
    "enabled": true,
    "provider": "whisper",
    "endpoint": "http://localhost:9000/transcribe"
  }
}
```

Then:

- Talk into the mic in Open Notebook.
- Check your STT server logs to ensure requests are arriving.

If Open Notebook does not support STT natively, use a separate STT app (or Whisper script) to transcribe the audio to text, then paste text into Open Notebook.

---

### 6. Quick end‑to‑end test

1. **Start all services**:
   ```bash
   ollama serve
   # if you run separate servers:
   whisper-server --host 0.0.0.0 --port 9000
   tts-server --port 5002
   ```
2. Open **Open Notebook**.
3. Ask a question → verify:
   - LLM calls go to `llama3.1` in Ollama.
4. Run a doc search / RAG query → verify:
   - Embedding calls go to `nomic-embed-text`.
5. Use any **Listen / Speak / Mic** buttons, if present:
   - Verify requests hit STT/TTS endpoints (logs/console).

---

### 7. Send me your exact setup so I can give you a drop‑in config

To get this truly working, I need to match the exact format of **your** Open Notebook:

- How did you install it (Docker, local app, web UI)?
- Do you have a `config.json`, `.env`, or is everything in a GUI?
- What OS are you on?

If you can:

1. Paste your current Open Notebook config file(s) (redact any keys).
2. Or send a screenshot / copy of the LLM/Embeddings/Audio settings UI.

I’ll respond with:

- A fully filled‑out config block for:
  - `llm` (Ollama llama3.x),
  - `embeddings` (Ollama nomic-embed-text),
  - `tts` (matching whatever engine you choose),
  - `stt` (Whisper or equivalent),
- Plus any CLI commands you need to run to launch those services.

USER [2025-12-30 13:52:58]: I don't see a settings page in open notebook that allows me to make the changes you suggested

ASSISTANT [2025-12-30 13:53:16]: You’re right to be confused—**Open Notebook doesn’t (yet) have a built‑in “use Ollama + custom TTS/STT” settings UI** like I described generically. You have to wire things up more manually, depending on which “Open Notebook” project you’re using.

There are *several* similarly named projects (Jupyter Open Notebook, open‑notebook LLM app, etc.), so first I’ll narrow that down, then outline realistic options.

---

### 1. Clarify which “Open Notebook” you’re using

Can you tell me:

1. How you installed it?
   - `pip install ...` / `npm install ...` / Docker / downloaded a desktop app?
2. The command you run to start it? (e.g. `open-notebook`, `npm run dev`, `jupyter notebook`, etc.)
3. Any GitHub link or website you used to get it?

Once I know the exact project, I can:

- Point you to the correct config file (if it has one), or  
- Tell you plainly “this app can’t be pointed at Ollama directly; here’s the workaround”.

For now I’ll cover **two likely scenarios**.

---

### 2. If you actually mean “Jupyter Notebook” / classic notebooks

If what you’re using is **Jupyter Notebook / JupyterLab** (the usual “open a notebook in the browser” environment), then:

- There is **no central LLM setting page**, because Jupyter is just a Python environment.
- You connect to Ollama / embeddings / TTS / STT by writing Python code in each notebook.

#### 2.1. Use Ollama from a notebook

```python
import requests
import json

OLLAMA_URL = "http://localhost:11434"

def ollama_chat(prompt, model="llama3.1"):
    resp = requests.post(
        f"{OLLAMA_URL}/api/chat",
        json={
            "model": model,
            "messages": [{"role": "user", "content": prompt}],
            "stream": False
        }
    )
    resp.raise_for_status()
    data = resp.json()
    return data["message"]["content"]

print(ollama_chat("Explain transformers in 2 sentences."))
```

#### 2.2. Embeddings via Ollama

```python
def ollama_embed(text, model="nomic-embed-text"):
    resp = requests.post(
        f"{OLLAMA_URL}/api/embeddings",
        json={"model": model, "prompt": text}
    )
    resp.raise_for_status()
    return resp.json()["embedding"]

vec = ollama_embed("Hello, world")
len(vec), vec[:5]
```

You’d then store these vectors in

… [16717 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/8cf02d536.md] …

icle2",
    "https://example.com/article3"
]

for url in articles:
    requests.post(f"{API_BASE}/sources", json={
        "notebook_id": NOTEBOOK_ID,
        "type": "link",
        "url": url,
        "embed": True  # Auto-generate embeddings
    })
```

### 2. Bulk Note Creation

```python
notes = [
    {"title": "Finding 1", "content": "..."},
    {"title": "Finding 2", "content": "..."},
]

for note in notes:
    requests.post(f"{API_BASE}/notes", json={
        **note,
        "note_type": "human",
        "notebook_id": NOTEBOOK_ID
    })
```

### 3. Automated Q&A

```python
# Ask questions programmatically
response = requests.post(f"{API_BASE}/search/ask/simple", json={
    "question": "What are the main themes?",
    "strategy_model": "model:gpt-5-mini",
    "answer_model": "model:gpt-5-mini",
    "final_answer_model": "model:gpt-5-mini"
})

answer = response.json()["answer"]
print(answer)
```

---

## 📖 Full Documentation

- **[Complete API Reference](https://raw.githubusercontent.com/lfnovo/open-notebook/main/docs/development/api-reference.md)** - Every endpoint documented
- **Interactive Docs**: `http://YOUR_SERVER_IP:5055/docs` - Try it live
- **[GitHub Repo](https://github.com/lfnovo/open-notebook)** - Source code and examples

---

**TL;DR**: Yes, Open Notebook has a full REST API at port 5055. You can create notebooks, add sources/notes, search, chat, generate podcasts—everything the UI does, plus more. Check `/docs` on your server for interactive exploration.
