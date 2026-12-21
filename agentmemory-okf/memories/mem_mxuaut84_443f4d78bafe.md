---
type: Fact
title: # Create second Telegram account with one number

source: hermes
session_id: loc
description: # Create second Telegram account with one number

source: hermes
session_id: local-6f0a84ffc99c020dd9e94d35c04a0e449d0fed249d24980def5fe5e9f2eb4268
resource: hermes://session/local-6f0a84ffc99c020dd9e
resource: agentmemory://memory/mem_mxuaut84_443f4d78bafe
tags: ["okf", "okf-hermes", "hermes", "/Volumes/davec"]
timestamp: 2026-12-19T10:54:04.325Z
source: agentmemory
strength: 7
---
# Content

# Create second Telegram account with one number

source: hermes
session_id: local-6f0a84ffc99c020dd9e94d35c04a0e449d0fed249d24980def5fe5e9f2eb4268
resource: hermes://session/local-6f0a84ffc99c020dd9e94d35c04a0e449d0fed249d24980def5fe5e9f2eb4268

# Conversation

- **Session ID:** `local-6f0a84ffc99c020dd9e94d35c04a0e449d0fed249d24980def5fe5e9f2eb4268`
- **Source:** local
- **Model:** kilo-auto/efficient
- **Started:** 2026-10-30T17:46:08Z
- **Ended:** 2026-10-30T23:46:21Z
- **Messages:** 5
- **CWD:** `/Volumes/davec`
- **Tokens:** 28197 in / 922 out

---

### 👤 User — 2026-10-30T17:46:08Z

how do I create a second Telegram account if I only have a single phone number?

### 🤖 Assistant — 2026-10-30T17:46:15Z

<details><summary>Reasoning</summary>

The user asks a general question about Telegram. This is a factual question, not a task requiring tools. Answer concisely.

Telegram allows adding multiple accounts on one device, but creating a *second account* requires a second phone number — Telegram requires a phone number per account. Options:
1. Telegram's own anonymous numbers via Fragment (blockchain-based, buy with TON) — official Telegram-supported.
2. Buy a cheap second SIM / eSIM.
3. Virtual numbers from services — risky, many are blocked/banned by Telegram.
4. Use Telegram's "add account" on same device — but still needs another number.

Also note: you can't have two accounts with the same number. But there's a subtlety: Telegram allows multiple accounts on one app. Also Telegram has username-based contact so people can reach you without number.

Also there's the "Telegram Premium" — no, doesn't allow extra numbers.

Fragment.com anonymous numbers: +888 numbers purchased with TON, officially supported by Telegram, valid for login. Cost ~$10-50+ depending on number scarcity.

Practical recommendation: Fragment anonymous number or a cheap eSIM (e.g., prepaid data-less eSIM that can receive SMS).

Answer briefly. No tool needed. Keep concise.

Should I verify current Fragment pricing? It changes. I could do a quick web search to be accurate, but the general answer is stable. The user asked "how do I" — a short practical answer. Maybe a quick search for current Fragment prices would help accuracy. Let's do one quick search to avoid stale pricing.

</details>

**Tool call: web_search**

```json
{
  "limit": 5,
  "query": "Telegram anonymous number Fragment +888 price second account 2026"
}
```

**Tool call: web_search**

```json
{
  "limit": 5,
  "query": "create second Telegram account single phone number options eSIM virtual number"
}
```

### 🤖 Assistant — 2026-10-30T17:46:21Z

<details><summary>Reasoning</summary>

Answer concisely: Telegram requires a unique number per account — no way around it. Options ranked by practicality.

Keep it short.

</details>

Telegram requires one unique number per account — there's no way to split your existing number, but you don't need a second SIM either. Three real routes:

**1. Cheapest reliable: rent a virtual number you control** (~$10–25/mo)
Services like Numero eSIM, Yesim, eSIMfly sell a *private* number that receives SMS in-app or via dashboard. Must be a dedicated number (not a shared "free SMS receive" page — anyone reading that page can steal the account, and Telegram often refuses those numbers or routes the code to the number's previous owner).
- Telegram → Settings → tap your profile → **Add Another Account** → enter the rented number → code from the service's app.
- Telegram allows up to **3 accounts** in one app, switchable with a tap.

**2. Free-ish: a data-only eSIM** (Keepgo, Airalo, etc.) if your iPhone has Dual SIM/eSIM headroom. Some carriers give a real MSISDN that can receive SMS; verify before buying.

**3. Official but expensive: a +888 collectible number from Fragment**
Telegram's own blockchain numbers, no SIM or carrier, code arrives on fragment.com. Downside: all 136k were sold out in 2022, so you buy from a reseller — the floor is currently roughly **300–2,600 GRAM (~$480–$3,500)**, plus 5% fee and sometimes Sumsub ID verification. Only worth it if you want zero carrier tie, not just a second account.

**Gotchas**
- You can't reuse your own number, and you can't move an existing account's number to 
