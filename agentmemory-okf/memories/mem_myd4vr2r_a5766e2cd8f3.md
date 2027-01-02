---
type: Fact
title: Creating OPEN_NOTEBOOK_AUTH_TOKEN — Abacus ChatLLM session, 2025-12-31
source: a
description: Creating OPEN_NOTEBOOK_AUTH_TOKEN — Abacus ChatLLM session, 2025-12-31
source: abacus | session: abacus:c3222649d | date: 2025-12-31 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_p
resource: agentmemory://memory/mem_myd4vr2r_a5766e2cd8f3
tags: ["abacus", "conversation", "chatllm", "abacus-session:c3222649d", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:14:24.590Z
source: agentmemory
strength: 7
---
# Content

Creating OPEN_NOTEBOOK_AUTH_TOKEN — Abacus ChatLLM session, 2025-12-31
source: abacus | session: abacus:c3222649d | date: 2025-12-31 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, OPENAI_GPT5_1
raw: ~/data/abacus-export/raw/c3222649d.json | transcript: /home/davec/data/abacus-export/normalized/markdown/c3222649d.md
record-sha256: 79fbc43a 0b39786a e6cd908a 23be812a 2c458c75 69893898 8cc77a11 30286313 | content-sha256: a92079f8 658ef704 f5e1a7a0 5b91ee1c 81820e18 833d29a5 073be443 7c21c1d2
USER [2025-12-31 09:32:51]: How I find or create OPEN_NOTEBOOK_AUTH_TOKEN for open-notebook api calling?

ASSISTANT [2025-12-31 09:33:02]: To find or create an `OPEN_NOTEBOOK_AUTH_TOKEN` (commonly referred to as a Jupyter Notebook token), you can use several methods depending on whether you are trying to retrieve an existing token or set a custom one for a new session.

### Finding an Existing Token
If you have a Jupyter Notebook server already running, you can retrieve its authentication token using the command line:

*   **List Running Servers:** Open your terminal or command prompt and run:
    ```bash
    jupyter notebook list
    ```
    This will display all active servers along with their URLs and tokens. The token is the long alphanumeric string following `?token=` in the URL [Stack Overflow](https://stackoverflow.com/questions/46551551/list-running-jupyter-notebooks-and-tokens).
*   **Using the Server List Command:** Alternatively, you can use:
    ```bash
    jupyter server list
    ```
    This command works for both Jupyter Notebook and JupyterLab instances [Stack Overflow](https://stackoverflow.com/questions/46551551/list-running-jupyter-notebooks-and-tokens).
*   **Terminal Shortcut:** If you have access to the terminal where the notebook was originally started, pressing `Ctrl + C` once (do not press it twice or it will shut down) will display the full URL and token as part of the shutdown confirmation prompt [Stack Overflow](https://stackoverflow.com/questions/46551551/list-running-jupyter-notebooks-and-tokens).

### Creating or Setting a Custom Token
If you want to start a new notebook session with a specific token for your API calls, you can define it at startup:

*   **Command Line Argument:** Start your notebook with the following flag:
    ```bash
    jupyter notebook --IdentityProvider.[REDACTED_SECRET]
    ```
    Note that `--NotebookApp.token` and `--ServerApp.token` are older versions of this flag and may be deprecated in newer releases [Stack Overflow](https://stackoverflow.com/questions/47492150/how-do-i-set-a-custom-token-for-a-jupyter-notebook).
*   **Configuration File:** You can permanently set a token by editing your `jupyter_notebook_config.py` file (usually found in `~/.jupyter/`). Add or uncomment the following line:
    ```python
    c.IdentityProvider.[REDACTED_SECRET]
    ```

### Using Tokens in API Calls
Once you have the token, you must include it in the header of your API requests to authenticate. The standard format is:
*   **Header:** `Authorization: token <your_token>`
*   **URL Parameter:** You can also append it directly to the URL as `?token=<your_token>` for simple GET requests [Microsoft Learn](https://learn.microsoft.com/en-us/previous-versions/office/office-365-api/how-to/onenote-auth).

USER [2025-12-31 09:34:00]: How is Jupyter Notebook associated with open-notebookj

ASSISTANT [2025-12-31 09:34:06]: It isn’t, as far as public tooling and docs go.

“Jupyter Notebook” is the well‑known interactive notebook server from Project Jupyter.  
“open‑notebook” / `OPEN_NOTEBOOK_AUTH_TOKEN` sounds like:

- either a **separate library/service** you’re using that happens to call its env var `OPEN_NOTEBOOK_AUTH_TOKEN`, or  
- an **internal name** in your codebase / company project.

There’s no standard project in the Jupyter ecosystem called “open‑notebook” that officially defines `OPEN_NOTEBOOK_AUTH_TOKEN`, and Jupyter itself does **not** use that env var name. Jupyter’s usual mechanisms are:

- command‑line flags (`--IdentityProvider.token=...`, older: `--ServerApp.token=...`, `--NotebookApp.token=...`)
- config file options (`c.IdentityProvider.token = "..."`)
- or just the random token it generates when starting.

So, in short:

- Jupyter Notebook != open‑notebook  
- Any `OPEN_NOTEBOOK_AUTH_TOKEN` linkage is coming from **your open‑notebook API/client code**, not from vanilla Jupyter.

If you can paste:

- the **exact package name** (e.g. `pip show ...`) or  
- the **code snippet** where `OPEN_NOTEBOOK_AUTH_TOKEN` is mentioned  

I can look at it and tell you precisely how that env var is supposed to be set and how (if at all) it relates to a Jupyter server.

USER [2025-12-31 09:36:10]: I am trying to integrate open-notebook with the MCP server basic-memory in order to have the integration create notebook entries when a memory is created.

ASSISTANT [2025-12-31 09:36:25]: Got it—that context helps a lot.

Right now there are three **separate pieces** in play:

1. **Open Notebook** (a “notes / notebook” web service with an API and `OPEN_NOTEBOOK_AUTH_TOKEN`)
2. **MCP server `basic-memory`** (Memory inference / storage server)
3. **Your LLM / MCP client** that talks to both and should create notebook entries when memories are created.

These don’t have any built‑in, official integration with each other, so you’re essentially wiring them together yourself. That’s why the env var name (`OPEN_NOTEBOOK_AUTH_TOKEN`) is not something Jupyter would know about.

Below is how you should think about this, and a concrete path to get it working.

---

### 1. What `OPEN_NOTEBOOK_AUTH_TOKEN` really is in this setup

In your integration, `OPEN_NOTEBOOK_AUTH_TOKEN` is:

- Just an **API token for the Open Notebook HTTP API**
- An environment variable **your integration code reads** to authenticate outgoing HTTP calls

It is **not** a Jupyter token, and it’s not created by basic-memory. You (or Open Notebook’s UI) must create it in Open Notebook itself, then you export it into the environment where your MCP client or integration code runs.

#### Typical pattern

Your integration likely does something like:

```ts
const [REDACTED_SECRET];
const resp = await fetch('https://api.open-notebook.io/notebooks', {
  method: 'POST',
  headers: {
    'Authorization': `Bearer ${token}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({ title, content }),
});
```

So your job is:

1. Get a **personal / app API token** from the Open Notebook service.
2. Store it as `OPEN_NOTEBOOK_AUTH_TOKEN` in the environment.

---

### 2. How to get the Open Notebook token

This depends on how Open Notebook exposes auth, but almost always one of these:

1. **From a Web UI**
   - Log into Open Notebook in the browser.
   - Look for:
     - “API Tokens” / “Developer Settings” / “Integrations” / “Account” / “Settings”.
   - Click “Create token” or similar.
   - Copy the resulting token string.

2. **From a CLI or config command** (if the project provides one)
   - For example (pseudocode):
     ```bash
     open-notebook auth login
     open-notebook tokens create "mcp-basic-memory"
     ```
   - Or they print a token after first login.

3. **From a config file**
   - Some self‑hosted services store app tokens in a YAML/TOML/JSON config (e.g. `~/.config/open-notebook/config.json`).

If you have a specific Open Notebook repo / docs link, I can look up the exact procedure. But conceptually, you are looking for:

> “How do I create an API token for the Open Notebook HTTP API?”

---

### 3. Wiring it into MCP `basic-memory` integration

Assuming you already have:

- MCP server `basic-memory` running (storing memories),
- And you want “When a memory is created, automatically create a notebook entry in Open Notebook”.

You typically do this in the **MCP client or a sidecar integration**, not in basic-memory itself, e.g.:

#### A. Configure environment

On the machine / container where your MCP client runs:

**Linux / macOS:**

```bash
export OPEN_NOTEBOOK_AUTH_[REDACTED_SECRET]
```

**Windows PowerShell:**

```powershell
$Env:OPEN_NOTEBOOK_AUTH_[REDACTED_SECRET]
```

#### B. Hook into memory creation

There are two common patterns:

1. **Client-side hook**  
   If your MCP client (or your own app that uses MCP) receives something like:

   ```json
   {
     "event": "memory.created",
     "data": {
       "id": "mem_123",
       "content": "...",
       "source": "user",
       "timestamp": "..."
     }
   }
   ```

   then—on receiving this—you call Open Notebook:

   ```ts
   async function onMemoryCreated(memory) {
     const [REDACTED_SECRET];
     if (!token) {
       throw new Error("OPEN_NOTEBOOK_AUTH_TOKEN is not set");
     }

     const title = `Memory ${memory.id}`;
     const content = memory.content;

     const resp = await fetch("https://<your-open-notebook-host>/api/notes", {
       method: "POST",
       headers: {
         "Authorization": `Bearer ${token}`,
         "Content-Type": "application/json",
       },
       body: JSON.stringify({
         title,
         body: content,
         // any other fields your Open Notebook API expects
       }),
     });

     if (!resp.ok) {
       const text = await resp.text();
       throw new Error(`Open Notebook API error: ${resp.status} ${text}`);
     }
   }
   ```

2. **Custom MCP tool**  
   Alternatively, you can add a tool t

… [90 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/c3222649d.md] …

saved, you either:
   - trigger that tool directly, or  
   - let the LLM call it as part of its workflow.

---

### 4. Confirm the token is being used correctly

To verify:

1. **Echo the env in your process**  
   Add a quick log in your integration:

   ```ts
   console.log("OPEN_NOTEBOOK_AUTH_TOKEN is", !!process.env.OPEN_NOTEBOOK_AUTH_TOKEN ? "set" : "missing");
   ```

2. **Try a manual API call with curl**

   ```bash
   curl -H "Authorization: Bearer $OPEN_NOTEBOOK_AUTH_TOKEN" \
        https://<your-open-notebook-host>/api/notes
   ```

   - If this returns a list or valid JSON, token works.
   - If you get 401 / 403, the token is wrong or missing, or the header format is different (check Open Notebook docs: it might require `X-Api-Key` or a query parameter instead of `Authorization: Bearer`).

---

### 5. Summary

- `OPEN_NOTEBOOK_AUTH_TOKEN` is **not** Jupyter-related; it is an **Open Notebook API key** env var your integration expects.
- You must:
  1. Create an API token in the Open Notebook service (via UI / CLI / config).
  2. Set it in your runtime as `OPEN_NOTEBOOK_AUTH_TOKEN`.
  3. In your MCP+basic-memory integration, hook into memory creation and POST to the Open Notebook API with that token.

If you can share:

- the URL or GitHub repo of the **Open Notebook** you’re using, and  
- any config snippet from your MCP/basic-memory setup that mentions `OPEN_NOTEBOOK_AUTH_TOKEN`,

I can give you very specific code and exact header/URL formats for the API calls.
