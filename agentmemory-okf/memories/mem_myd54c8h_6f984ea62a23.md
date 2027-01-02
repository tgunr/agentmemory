---
type: Fact
title: OpenClaw LAN Configuration — Abacus ChatLLM session, 2026-02-15
source: abacus |
description: OpenClaw LAN Configuration — Abacus ChatLLM session, 2026-02-15
source: abacus | session: abacus:45b49d341 | date: 2026-02-15 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project:
resource: agentmemory://memory/mem_myd54c8h_6f984ea62a23
tags: ["abacus", "conversation", "chatllm", "abacus-session:45b49d341", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:21:05.091Z
source: agentmemory
strength: 7
---
# Content

OpenClaw LAN Configuration — Abacus ChatLLM session, 2026-02-15
source: abacus | session: abacus:45b49d341 | date: 2026-02-15 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_2, OPENAI_GPT5_4, GEMINI_3_FLASH
raw: ~/data/abacus-export/raw/45b49d341.json | transcript: /home/davec/data/abacus-export/normalized/markdown/45b49d341.md
record-sha256: f077ac50 edda2dab e8cb8b4d 04765a19 b51e581c d97e6396 e3dcc2ba d2307482 | content-sha256: 55c52cbe aee39a1c 961de118 361944ac 1b3462da f66cba1c 62808e44 316057f0
USER [2026-02-15 16:14:39]: How do IO configure openclaw  on my Debian 12 server to be accessible from my LAN clients

ASSISTANT [2026-02-15 16:15:00]: ### What you need to do (high level)

To make **OpenClaw** on a **Debian 12 server** reachable by other machines on your **LAN**, you typically need to:

1. Make OpenClaw **listen on the server’s LAN interface** (not just `127.0.0.1`)
2. Ensure the server firewall allows the **OpenClaw port**
3. (Optionally) put it behind a **reverse proxy (NGINX/Caddy)** if you want HTTPS + nice hostname
4. Make sure LAN clients use the **server’s LAN IP / DNS name** and can route to it

Because “OpenClaw” could be either a **web UI**, an **API service**, or something else, the exact config depends on:
- what port it uses
- whether it’s running in Docker / systemd / a binary
- whether it has an “allowed hosts / CORS / bind address” setting

I’ll give you the standard Debian 12 patterns below; if you answer the 4 quick questions at the end, I can tailor it exactly.

---

### 1) Make OpenClaw bind to the LAN (not localhost)

#### If OpenClaw has a config setting like `host`, `bind`, or `listen_address`
Set it to one of these:

- **All interfaces (simplest on a trusted LAN):** `0.0.0.0`
- **Only your LAN interface (safer):** your server LAN IP, e.g. `192.168.1.10`

Examples of what you’re looking for in configs:
- `host: 0.0.0.0`
- `bind: 0.0.0.0`
- `listen: 0.0.0.0:PORT`
- `--host 0.0.0.0 --port 1234`

Then restart the service.

#### If it’s running under systemd
Often the bind address is in the service’s `ExecStart=` line or environment file.

Check:
- `systemctl status openclaw`
- `systemctl cat openclaw`

If you see it binding to `127.0.0.1`, you’ll need to change the arguments.

#### If it’s in Docker
You must publish the port to the host:

- In `docker run`: `-p 1234:1234`
- In `docker-compose.yml`:

```yaml
ports:
  - "1234:1234"
```

Also ensure the app inside the container listens on `0.0.0.0`, not `127.0.0.1` (common gotcha).

---

### 2) Verify it’s actually listening on the right interface

On the Debian server:

```bash
sudo ss -ltnp
```

You want to see something like:

- `LISTEN 0  ... 0.0.0.0:1234 ...`  (good)
or
- `LISTEN 0  ... 192.168.1.10:1234 ...` (good)

If it shows:

- `127.0.0.1:1234` (LAN clients will NOT be able to reach it)

---

### 3) Open the port in the Debian firewall (if enabled)

Debian 12 might have **ufw**, **firewalld**, raw **nftables**, or nothing.

#### If you use UFW
```bash
sudo ufw status
sudo ufw allow 1234/tcp
```

#### If you use firewalld
```bash
sudo firewall-cmd --state
sudo firewall-cmd --add-port=1234/tcp --permanent
sudo firewall-cmd --reload
```

#### If you use nftables directly
You’ll need to add a rule for TCP port `1234` in your `inet filter input` chain (share your ruleset and I’ll tell you the exact line).

Check current rules:
```bash
sudo nft list ruleset
```

---

### 4) Confirm from a LAN client

From another machine on the same LAN:

```bash
curl -v http://SERVER_LAN_IP:1234/
```

Or just open in a browser:
- `http://SERVER_LAN_IP:1234`

If it times out:
- firewall or routing issue

If it connects but you get “forbidden / host not allowed / CORS”:
- OpenClaw application-level allowed-hosts setting needs updating

---

### 5) Optional but recommended: give it a friendly LAN hostname + HTTPS

If you want `https://openclaw.lan/`:
- set an internal DNS record (router or Pi-hole) for `openclaw.lan -> 192.168.1.10`
- run Caddy/NGINX reverse proxy
- use an internal CA (or just HTTP on LAN if acceptable)

If you tell me whether you want HTTPS and what hostname you want, I’ll provide a clean Caddy or NGINX config.

---

### Quick questions so I can give you the exact commands/files

1) How are you running OpenClaw: **Docker**, **systemd service**, or **manual binary**?  
2) What port should it be accessible on (or what does it currently use)?  
3) What happens now from a LAN client: **timeout**, **connection refused**, or **page loads but errors**?  
4) Do you have a firewall enabled (`ufw status` / `firewall-cmd --state` / `nft list ruleset`)?

If you paste:
- output of `sudo ss -ltnp | grep -i claw` (or just the relevant line)
- and how it’s launched (compose file, service file, or command)

…I’ll tell you exactly what to change so it’s reachable from your LAN.

USER [2026-03-28 11:36:28]: What eco models are available for this system that can access tools and mcp servers?

ASSISTANT [2026-03-28 11:36:43]: If you mean **models in ChatLLM Teams / this environment** that can use **built-in tools** and potentially work with **MCP/external-service style workflows**:

### Short answer

- **Tool access**: this assistant can use the platform tools you see here, like:
  - web search
  - URL fetching
  - image generation
  - PDF generation
  - code execution
  - code/file editing tools
  - video analysis
  - email-to-self
  - DeepAgent redirect for larger tasks

- **MCP servers / external service connections**:
  - Direct MCP server access is **not available here in the normal chat toolset**
  - If you want to **connect to unsupported external services or use an MCP server**, the correct path is **DeepAgent**

### “Eco” models

I don’t have a reliable live list of which specific **eco-tier model names** in your workspace currently support which tool combinations unless you give me the exact provider/model names you’re seeing.

If you’re asking in the context of **RouteLLM APIs**, the auto-routing model is:

- `route-llm`

And the docs are here:
- [API docs](https://abacus.ai/help/developer-platform/route-llm/api)
- [Sample app](https://abacus.ai/app/route-llm-apis)

To get the **exact currently available model list**, including lower-cost/eco options, the documented way is to call:

- `GET /v1/models`

against:
- `https://routellm.abacus.ai/v1`

### Important distinction

#### In ChatLLM Teams chat
Model availability is controlled by your workspace/product UI, and tool access is mediated by the platform.

#### For MCP servers
If your goal is:
- “use this model with my MCP server”
- “connect to a custom external service”
- “browse/interact with services beyond the built-in tools”

then this chat interface is **not the place to directly wire that up**. For actually performing that setup/workflow, **DeepAgent** is the supported route.

### If you want, I can help in one of two ways

1. **Identify the cheapest practical model options** for your use case  
   Tell me the model names you see, and I’ll sort them by likely cost/performance/tool suitability.

2. **Show you how to check model availability programmatically** with RouteLLM  
   I can give you a `curl` / Python snippet for `GET /v1/models`.

If you want, I can also explain the difference between:
- **tool-capable chat models**
- **DeepAgent**
- **MCP/external-service integrations**

USER [2026-03-28 11:36:52]: typo I meant exo

ASSISTANT [2026-03-28 11:37:02]: If you are referring to **Exo** (the open-source framework for running LLMs on a distributed cluster of devices) or **Exa** (the AI-native search engine often used with MCP), here is how they relate to models, tools, and MCP servers:

### 1. Exo (Distributed Inference)
If you are using [Exo](https://github.com/exo-explore/exo), it is a framework that allows you to run models like **Llama 3**, **Mistral**, or **Gemma** across multiple devices (e.g., a fleet of Macs or Linux boxes) as if they were one powerful GPU.

*   **Available Models**: Exo supports any model compatible with `llama.cpp` or Hugging Face. This includes **Llama 3.1/3.2**, **Mistral Nemo**, and **Qwen 2.5**.
*   **Tool Use & MCP**: Exo itself provides an **OpenAI-compatible API**. To use tools or MCP servers with Exo, you typically connect an **MCP-compatible client** (like Claude Desktop, Cursor, or a custom script) to the Exo API endpoint.
*   **How to connect**: You would point your client to `http://<exo-host>:1234/v1` and use a model that is "function-calling" capable (like Llama 3.1).

### 2. Exa (AI Search + MCP)
If you meant **Exa** (formerly Metaphor), it is one of the most popular **MCP Servers** used today for giving models real-time web access.

*   **Exa MCP Server**: This allows models to perform "neural search" (searching by meaning rather than keywords).
*   **Capabilities**: It provides tools like `Web Search_exa`, `get_code_context_exa` (for GitHub/StackOverflow), and `crawling_exa` to pull clean markdown from any URL.
*   **Compatible Models**: Any model that supports tool-calling can use the Exa MCP server. In this system, **DeepAgent** is the best way to utilize Exa if you want to perform deep research or complex web-connected tasks.

### 3. Models in this system (ChatLLM Teams)
In this specific environment, you have access to several high-tier models that are natively "tool-aware":

*   **Gemini 3.5 / 3 Flash**: Highly capable at using the built-in tools (Search, Code Execution, etc.).
*   **DeepAgent**: This is our most powerful "Exo-scale" agent. It is designed specifically to handle multi-step tasks, connect to external services, and manage complex workflows that standard chat models cannot.

### Summary Table

| Feature | Exo (Distributed) | Exa (Search) | DeepAgent (This System) |
| :--- | :--- | :--- | :--- |
| **Primary Use** | Running huge models on cheap hardware | Real-time web/code search | Complex task automation |
| **MCP Support** | Via OpenAI-compatible API | Is an MCP Server | Can connect to MCP-like services |
| **Best Model** | Llama 3.1 (8B to 405B) | N/A (it's a tool) | Custom high-reasoning models |

**Which one are you looking to set up?**
- If you want to **run a local model** on your Debian server using Exo, I can give you the installation steps.
- If you want to **give your AI web search powers** using Exa, I can show you how to use our search tools or redirect you to DeepAgent.
