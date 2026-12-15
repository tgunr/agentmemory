---
type: Fact
title: # Fix Ollama 404 model not found error

source: hermes
session_id: local-bfcf2f1
description: # Fix Ollama 404 model not found error

source: hermes
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
resource: hermes://session/local-bfcf2f1306cbc65a0b5400b45e32b
resource: agentmemory://memory/mem_mxk7cp0t_a97339eb0a81
tags: ["okf", "okf-hermes", "hermes", "/Volumes/projects/Products/LaserUV"]
timestamp: 2026-12-13T09:30:15.643Z
source: agentmemory
strength: 7
---
# Content

# Fix Ollama 404 model not found error

source: hermes
session_id: local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4
resource: hermes://session/local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4

# Conversation

- **Session ID:** `local-bfcf2f1306cbc65a0b5400b45e32b6b84fab5a90dcbf640a80db9681cb7db9f4`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-12T06:18:35Z
- **Messages:** 55
- **CWD:** `/Volumes/projects/Products/LaserUV`
- **Tokens:** 45343 in / 13863 out

---

### 👤 User — 2026-12-12T06:19:29Z

Trying to use an ollama local model and I get this:
❯ hello
────────────────────────────────────────
⚠️  Attempt 1/3, not retryable failed: HTTP 404: The requested model 'satgeze/gemma4-12b-uncensored-1.5m:latest' does not exist. Please use an exact model id as listed on /api/gateway/models. If this is a newly released model, please try again in a few minutes.
❌ Kilo Code rejected the request and retrying won't help: HTTP 404: The requested model 'satgeze/gemma4-12b-uncensored-1.5m:latest' does not exist. Please use an exact model id as listed on /api/gateway/models. If this is a newly released model, please try again in a few minutes.
   💡 Model 'satgeze/gemma4-12b-uncensored-1.5m:latest' isn't available on Kilo Code. Pick another with /model.

────────────────────────────────────────
☤ Hermes
Model 'satgeze/gemma4-12b-uncensored-1.5m:latest' isn't available on Kilo Code. Pick a different model with /model (or hermes model in a terminal).

Provider said: HTTP 404: The requested model 'satgeze/gemma4-12b-uncensored-1.5m:latest' does not exist. Please use an exact model id as listed on
/api/gateway/models. If this is a newly released model, please try again in a few minutes.
────────────────────────────────────────

─ 2.6s · 12:10 AM
  ✓ Model switched: satgeze/gemma4-12b-uncensored-1.5m:latest
    Provider: Custom endpoint
    Context: 262,144 tokens
    ⚠ Note: could not reach this Ollama endpoint's `/api/tags` model listing to validate `satgeze/gemma4-12b-uncensored-1.5m:latest`. Hermes will save the model name, but local Ollama model discovery could not verify it.
    Reasoning effort: medium
    (session only — add --global to persist)

### 🤖 Assistant — 2026-12-12T06:19:36Z

<details><summary>Reasoning</summary>

rt1.0.eeb8OayRf6zrq6EEKbXVYXLMUGT588keLB0QsH7nyIohF9Ri/7VmCKZfKfZz51JksUpwrkRMMOeASvuZVJwNILtTG1rhE/xN1KRjsHhgUOo/Tv5sSiO7xLMrKkXHN79Q2fJKXhrAtinCqGj4XnyohaHcuLOpHZ8dS+boMtADE9mozuMmzOMr1MoneL1Z/LEWE/N58BQzNUO8F23+GB7P8ML9ZSP1GWUXvrlVXmNe2D0mRlKbqCsDiZCIUdfYGHuwjawQmyLl4+dNn1aMDLfHgNGQrxtK/vnxmTWuak8G3HcMmbp1EvUS0Y59mbdlxcQJB1DsqUNjRj82+HM3OpkNKD9J/bD8axjNTkfCTpB0v5m7UF6c8N9vxKxrAvhXuIov+GhZI9yjKWSh/oZdb+14i9+QLSUXGSOPgwOqNw2L2iYWOvHk5tfVc5o7EyFsE+JSTykp0Dc/JLHTM0yBE/+CcTxCsw54IrUZ5+HCqI/JrVDhhYDKaCcxgGDOc2DA3j8WnTIrECSaIK/jy51lfDfk+o/XP90roNDqaCFbme1lEsugEOaTDQ+fcuSm9iFaUffzvgoC5CbjJK9rvRd2FPFxMKcsITLVXsG/h4ekMs/m3lSPFGHJfAJSFw981cn/dBJHu+4HzqicpkOejLsYNlqooTW3dR/EKHbK/4KsKBiZ3Ey3mOFmihhal19NOGADYNOfi9su1REFPNJtImclyFyZUx6z6ecfTloAGEB0sxtsgJZvSVVEgoEItWx55kwuFWqXZcdV9Bx80q5Zxxin8hvnJpbGRUOt8V7/F5CrBLwuHJivY2MNEwt7pqEZHFVdLL9KIZQVkQec3LJ6TKpBAOII39TbRr+NL1iEEIJ9VUqPZMRF9tub71EIYS+BmITz2vLYGibIDMWmn6y/xev3Lfl+y79PI+tacp/a832+flGnScD/RPq6WxfGLl3+N5EnTXdpqYLrjULAVpKYNDMAI8b5bQO5zvhVVkssCoMYGTcffrxxzR3klWfBkaj2oXNU3unchdtuE4P+2MLXprhBfzBua6uiYjNZ6Pw0KMXKMmGLobACDpLARGL8da2+yF3G9rH/OFUCOOa0+jPgvLf7bxS6yPSitYYdkDNdYF3hg8lE/DtpDGd2yeQggm516j/ed1m7GwzvDqWCKy1LX7nnb971DpOlDUERtUwJSerwGIvmTlPIG8xq/RvP0ILNgYHRtLUdjvcdqq+Sqm00uhPY0UemV4EXMtqZ4VCacijfVhhr+JbcW28vhQ0ddmYmiWO2WX55LEWlZD2NHCS+GV66qjV65EULXAuIPy6bPsutKg==

</details>

**Tool call: skill_view**

```json
{
  "name": "local-model-providers"
}
```

**Tool call: terminal**

```json
{
  "command": "which ollama; ollama list 2>&1 | head -40; echo ---; curl -s --max-time 5 http://127.0.0.1:11434/api/tags | head -c 2000"
}
```

### 🤖 Assistant — 2026-12-12T06:20:16Z

<details><summary>Reasoning</summary>

rt1.0.VwpMRnvY7I/gT9mvfx/DsrhEBlqrv0YNhXSPEd70OvgxTE/QelkCaKtBn5kvihoHSAdXmp5BrU5Ws7/+eJnP5TAkCSdCOIfFZxL+wriqOH+JfBJ9IeqnwNDt5Rae4GrgeOTn54ZT/r5/JsUWRPDAVfvnA9B6nU9fFbHBsvp5GbHlkWSP4Gc5NaUerhMYXUJ+E8/hQe8q5INtdyrBo3ONgdc4bQzam/dnb5jP7mZhb
