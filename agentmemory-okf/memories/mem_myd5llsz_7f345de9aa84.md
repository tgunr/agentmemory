---
type: Fact
title: Kilocode vs Hermes Comparison — Abacus ChatLLM session, 2026-06-12
source: abacu
description: Kilocode vs Hermes Comparison — Abacus ChatLLM session, 2026-06-12
source: abacus | session: abacus:7258e7d48 | date: 2026-06-12 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proje
resource: agentmemory://memory/mem_myd5llsz_7f345de9aa84
tags: ["abacus", "conversation", "chatllm", "abacus-session:7258e7d48", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:34:30.470Z
source: agentmemory
strength: 7
---
# Content

Kilocode vs Hermes Comparison — Abacus ChatLLM session, 2026-06-12
source: abacus | session: abacus:7258e7d48 | date: 2026-06-12 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, OPENAI_GPT5_2, OPENAI_GPT5_5_LOW_THINKING
raw: ~/data/abacus-export/raw/7258e7d48.json | transcript: /home/davec/data/abacus-export/normalized/markdown/7258e7d48.md
record-sha256: 6c88344c 082cdbd5 30f88b99 3d001e7a 80483e05 2d157a71 280fa77b b1e4bbd4 | content-sha256: bfedda08 a93c94b5 9315075b 3fea7bab 401d2410 2e086eae 3ae8d372 d9e0f530
USER [2026-06-12 06:44:52]: Compare kilocode to hermes in terms of compatibility, usage, cost

ASSISTANT [2026-06-12 06:45:31]: Kilo Code and Hermes Agent represent two distinct approaches to AI agents in 2026. While both are built on open-source cores and offer high model flexibility, Kilo Code is specialized for IDE-integrated developer productivity, whereas Hermes Agent is designed for persistent, self-improving, and autonomous task execution.

### Compatibility
Both platforms are designed to be model-agnostic, though they integrate with the ecosystem in different ways:

*   **Kilo Code:** Features extensive support for over 500 models via 30–60+ providers. It is highly compatible with major frontier models (Claude, GPT, Gemini) and specialized coding models (DeepSeek, Qwen). It offers a "Bring Your Own Key" (BYOK) system or use of the Kilo Gateway with zero markup. It is primarily built as an extension for VS Code and JetBrains. [kilo.ai](https://kilo.ai/docs/ai-providers)
*   **Hermes Agent:** Deeply integrated with the Nous Research ecosystem. It is compatible with any OpenAI-style API, including OpenRouter (200+ models), Anthropic, and local backends like Ollama and vLLM. It is often paired with models that excel at tool-calling and long-context reasoning, such as Claude 3.5/4.x Sonnet or DeepSeek V4. [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com/)

### Usage
The primary difference lies in the environment and the "agentic" workflow:

*   **Kilo Code:** Primarily used within the developer's IDE for real-time coding tasks. It features multiple "modes" (Plan, Code, Debug), inline autocomplete, and codebase-wide understanding. It is an interactive tool meant to augment the developer's direct workflow. [kilo.ai](https://kilo.ai/)
*   **Hermes Agent:** Used as a standalone autonomous agent. It features a "Learning Loop" where it creates and refines its own skills over time. It supports persistent memory, subagent delegation, and background scheduling (CRON). It can be accessed via CLI, web interfaces, or messaging apps like Telegram and Discord, and it runs tasks in various sandboxed environments (Docker, SSH, Modal). [github.com/nousresearch/hermes-agent](https://github.com/nousresearch/hermes-agent)

### Cost
Both tools are open-source and free to download, with total costs being a factor of inference (tokens) and hosting.

*   **Kilo Code:**
    *   **Extension/Core:** Free.
    *   **Token Costs:** Pay-as-you-go at direct provider rates (BYOK).
    *   **Subscriptions:** Optional "Kilo Pass" tiers (e.g., $19/mo Starter, $49/mo Pro) provide a pool of credits with bonus value, useful for high-volume coding.
    *   **Local:** Free (requires local GPU hardware). [kilo.ai/pricing](https://kilo.ai/pricing)
*   **Hermes Agent:**
    *   **Core:** Free (MIT License).
    *   **Infrastructure:** Typically requires a VPS (starting at ~$5/mo) or local hosting.
    *   **Token Costs:** Entirely dependent on the chosen model/provider. Many users choose budget-friendly API providers or local models like Ollama to keep monthly costs under $50, though using premium frontier models for long-running autonomous tasks can scale into hundreds of dollars. [hostinger.com](https://www.hostinger.com/tutorials/hermes-agent-cost)

In summary, choose **Kilo Code** if you want seamless AI assistance directly inside your code editor with a predictable credit-based cost model. Choose **Hermes Agent** if you need a persistent, autonomous assistant that lives outside the IDE and "learns" how to handle complex, recurring tasks.

USER [2026-06-12 13:27:45]: How do I integrate or access Kilo Gateway with Hermes? I need the specific steps to integrate Hermes into the Kilo models.

ASSISTANT [2026-06-12 13:29:18]: ### Integrate Hermes Agent with **Kilo Gateway** (so Hermes can use Kilo’s model catalog)

Hermes already has a first-class **`kilocode`** provider. You basically: (1) get a Kilo Gateway API key, (2) put it in `~/.hermes/.env` as `KILOCODE_API_KEY`, (3) select `kilocode` + a Kilo model ID like `anthropic/claude-sonnet-4.6`.

#### 1) Get your Kilo Gateway API key
Kilo’s docs say to get a Gateway API key from your Kilo account profile in the dashboard (scroll to bottom and copy it). See “Kilo Gateway API Key” steps in Kilo’s setup guide: [Kilo — Setup & Authentication](https://kilo.ai/docs/getting-started/setup-authentication).

#### 2) Add it to Hermes’ env file
Hermes expects the Kilo key in `~/.hermes/.env` as:

```bash
KILOCODE_[REDACTED_SECRET]
```

This is explicitly listed in Hermes’ provider table (“Kilo Code — `KILOCODE_API_KEY` in `~/.hermes/.env` (provider: `kilocode`)”): [Hermes — AI Providers](https://hermes-agent.nousresearch.com/docs/integrations/providers).

#### 3) Pick the provider + model in Hermes (interactive)
Run:

```bash
hermes model
```

Then choose **Kilo Code** / **`kilocode`** as the provider and select a model ID.

Model IDs on Kilo Gateway use the format `provider/model-name` (for example `anthropic/claude-sonnet-4.6`): [Kilo — Models & Providers](https://kilo.ai/docs/gateway/models-and-providers).

#### 4) Or set it directly via CLI (explicit command)
Once the key is set:

```bash
hermes chat --provider kilocode --model anthropic/claude-sonnet-4.6
```

(Those model IDs are Kilo Gateway model strings; Hermes just passes them through.)

#### 5) How to browse Kilo’s available models (so you know what to type)
Kilo Gateway exposes a models endpoint:

`GET https://api.kilo.ai/api/gateway/models` (no auth required) — [Kilo — Models & Providers](https://kilo.ai/docs/gateway/models-and-providers)

#### 6) (Optional) Set it permanently in `~/.hermes/config.yaml`
Hermes writes something like this when you switch models via the UI/picker (example schema shown in Hermes docs): [Hermes — Configuring Models](https://hermes-agent.nousresearch.com/docs/user-guide/configuring-models)

```yaml
model:
  provider: kilocode
  default: anthropic/claude-sonnet-4.6
  base_url: ""
  api_mode: chat_completions
```

### Notes about “Kilo Auto” models
Kilo also has virtual auto models like `kilo-auto/frontier` and uses the `x-kilocode-mode` header to steer routing in some tiers: [Kilo — Models & Providers](https://kilo.ai/docs/gateway/models-and-providers). Hermes can still call `kilo-auto/frontier` as a model string, but if you need *mode-specific* routing (plan/code/debug via `x-kilocode-mode`), tell me what behavior you want and how you’re running Hermes (CLI vs gateway), because that may require a header-injecting proxy or a Hermes config hook rather than just selecting a model.

### Quick check
Do you want:
1) **A specific fixed model** (e.g., `anthropic/claude-sonnet-4.6`), or  
2) **Kilo Auto routing** (e.g., `kilo-auto/frontier` / `kilo-auto/balanced`)?

If you answer that, I’ll give you the exact recommended model string(s) to use in Hermes.

USER [2026-06-12 16:30:35]: I did all that and still get:

● hello
Initializing agent...

────────────────────────────────────────
⚠️  API call failed (attempt 1/3): AuthenticationError [HTTP 401]
   🔌 Provider: kilocode  Model: kilo-auto/balanced
   🌐 Endpoint: https://api.kilo.ai/api/gateway
   📝 Error: HTTP 401: You need to sign in to use this model.
   📋 Details: {'code': 'PAID_MODEL_AUTH_REQUIRED', 'message': 'You need to sign in to use this model.'}
   ⏱️  Elapsed: 0.66s  Context: 2 msgs, ~6,581 tokens
❌ Non-retryable error (HTTP 401): HTTP 401: You need to sign in to use this model.
❌ Non-retryable client error (HTTP 401). Aborting.
   🔌 Provider: kilocode  Model: kilo-auto/balanced
   🌐 Endpoint: https://api.kilo.ai/api/gateway
   💡 Your API key was rejected by the provider. Check:
      • Is the key valid? Run: hermes setup
      • Does your account have access to kilo-auto/balanced?
 ─  ⚕ Hermes  ──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────

     Error: Error code: 401 - {'error': {'code': 'PAID_MODEL_AUTH_REQUIRED', 'message': 'You need to sign in to use this model.'}, 'error_type':
     'paid_model_auth_required'}

ASSISTANT [2026-06-12 16:31:07]: ### What your error means

The key is reaching Kilo Gateway, but Kilo is rejecting access to the selected paid/auto model:

`PAID_MODEL_AUTH_REQUIRED: You need to sign in to use this model.`

Your Hermes config is using:

```yaml
provider: kilocode
default: kilo-auto/balanced
base_url: https://api.kilo.ai/api/gateway
```

The likely issue is **not Hermes syntax** — it is that `kilo-auto/balanced` requires authenticated Kilo Gateway account access/credits/sign-in state that your current API credential is not satisfying.

Also: your uploaded config contains live-looking secrets/API tokens. You should rotate the Kilo key and any MCP tokens shown in that file, then avoid sharing the full config publicly.

### Most likely causes

#### 1) `kilo-auto/balanced` requires Kilo account/paid access

The model `kilo-auto/balanced` is no

… [3304 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/7258e7d48.md] …

the same 401, the key/account is the issue.

If it works, then `kilo-auto/balanced` specifically requires additional account access or Kilo auto-routing support.

#### Step 5: Try a non-auto model from Kilo’s catalog

Fetch models:

```bash
curl https://api.kilo.ai/api/gateway/models
```

Pick an exact model ID from the returned list and test it:

```bash
hermes chat --provider kilocode --model provider/model-name
```

Example format:

```bash
hermes chat --provider kilocode --model anthropic/claude-sonnet-4.6
```

### About `kilo-auto/balanced`

Once fixed models work, try:

```bash
hermes chat --provider kilocode --model kilo-auto/balanced
```

If only this fails, then you need to check your Kilo account’s access to auto models/paid models. The error is specifically saying the account/key is not authorized for that model:

```text
PAID_MODEL_AUTH_REQUIRED
You need to sign in to use this model.
```

### Bottom line

Your current config is close, but I would change two things immediately:

1. Move the Kilo key from `config.yaml` to `~/.hermes/.env` as `KILOCODE_API_KEY`.
2. Test with a fixed Kilo model first, not `kilo-auto/balanced`.

Use:

```yaml
model:
  provider: kilocode
  default: anthropic/claude-sonnet-4.6
  base_url: https://api.kilo.ai/api/gateway
```

Then run:

```bash
hermes chat --provider kilocode --model anthropic/claude-sonnet-4.6
```

If that works, Hermes + Kilo Gateway integration is successful, and the remaining issue is access to Kilo’s auto model tier.
