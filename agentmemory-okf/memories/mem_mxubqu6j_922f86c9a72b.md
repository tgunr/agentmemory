---
type: Fact
title: # Research large UV printers within budget

source: hermes
session_id: local-dcb
description: # Research large UV printers within budget

source: hermes
session_id: local-dcbf4fe73d0c877305e9194d068c322b056e4d289f242b63feb098ddeccb2dd4
resource: hermes://session/local-dcbf4fe73d0c877305e9194d0
resource: agentmemory://memory/mem_mxubqu6j_922f86c9a72b
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-19T11:18:58.661Z
source: agentmemory
strength: 7
---
# Content

# Research large UV printers within budget

source: hermes
session_id: local-dcbf4fe73d0c877305e9194d068c322b056e4d289f242b63feb098ddeccb2dd4
resource: hermes://session/local-dcbf4fe73d0c877305e9194d068c322b056e4d289f242b63feb098ddeccb2dd4

# Conversation

- **Session ID:** `local-dcbf4fe73d0c877305e9194d068c322b056e4d289f242b63feb098ddeccb2dd4`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-16T11:15:07Z
- **Ended:** 2026-12-16T11:54:33Z
- **Messages:** 15
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 33541 in / 2372 out

---

### 👤 User — 2026-12-16T11:15:11Z

reference 00b4fd68f194 
That's not what I'm asking. I'm asking: is there a UV printer capable of printing something this large for this price?

### 🤖 Assistant — 2026-12-16T11:15:20Z

**Tool call: tool_describe**

```json
{
  "names": [
    "session_search"
  ]
}
```

### 🤖 Assistant — 2026-12-16T11:15:33Z

**Tool call: tool_call**

```json
{
  "calls": [
    {
      "name": "session_search",
      "arguments": {
        "query": "00b4fd68f194",
        "limit": 5
      }
    }
  ]
}
```

### 🤖 Assistant — 2026-12-16T11:15:46Z

**Tool call: vision_analyze**

```json
{
  "image_url": "/Users/davec/.hermes/webui/attachments/00b4fd68f194/Screenshot_2026-12-16_at_5.09.09_AM.png",
  "question": "Read all visible text: product, sizes/dimensions offered, and prices."
}
```

### 🤖 Assistant — 2026-12-16T11:17:33Z

**Tool call: web_search**

```json
{
  "query": "UV flatbed printer large format 24x36 price 2026 desktop $",
  "limit": 6
}
```

### 🤖 Assistant — 2026-12-16T11:17:48Z

No. Nothing in that price range can print something that large.

The $152.99–$359.99 is the price of the finished canvas, not a machine. To print a canvas that size yourself you'd need roughly:

| Bed size | Machine | Price |
|---|---|---|
| 13 × 16.5 in (desktop) | eufyMake E1 | ~$2,200–2,400 with ink |
| 16 × 24 in | PH-UV401 | ~$9,500 |
| 24 × 35/36 in | PH-UV601 / Xanté X-36 / Roland MO-240 | ~$11,500 / $41,000 / $30,000 |

So the cheapest printer that can actually handle a large canvas starts around $9,500–11,500, and a real 24×36 flatbed runs $30k–41k. Even the smallest desktop UV printer ($2,200) is ~6–14× the canvas price and can't print a big piece in one pass.

If you want large UV-printed art cheaply, the sane options are: buy the canvas, or have a local sign shop print your file on their flatbed (usually tens of dollars per piece). If you want to own a printer, tell me the largest piece you'd realistically make and I'll narrow it to the 2–3 models that fit.

### 👤 User — 2026-12-16T11:19:39Z

You're still not understanding,

### 🤖 Assistant — 2026-12-16T11:20:02Z

**Tool call: clarify**

```json
{
  "questions": [
    {
      "choices": [
        "Whether a $153–360 UV-printed piece that large is realistic at all (is the listing's claim plausible?)",
        "Which UV printer to buy if I want to produce and sell pieces like this",
        "What a printer that handles this size actually costs, broken down",
        "Whether the listing is legit / really UV ink at that size"
      ],
      "question": "Let me stop guessing. Which question are you actually asking about that canvas listing?"
    }
  ]
}
```

### 🤖 Assistant — 2026-12-16T11:24:21Z

Two different "for that price" readings, and they answer differently:

**Can the machine print a canvas that large?** Yes, up to its bed:

| Machine | Bed | Machine price | Largest canvas in one pass |
|---|---|---|---|
| PH-UV401 | 16 × 24 in | ~$9,490 | 16×24 (a medium canvas) |
| PH-UV601 | 24 × 35 in | ~$11,490 | 24×35 (a large canvas) |

A stretched canvas is ~1–1.5 in thick, well inside a flatbed's clearance, and UV ink on canvas is a normal substrate. If the listing's piece is bigger than 24×35, neither machine covers it and you're in $30k+ territory (Roland MO-240, Xanté X-36).

**Can you make one for $153–360?** That's the per-piece price, and yes, that's realistic for someone who already owns the machine: canvas blank ~$20–40 plus a few dollars of ink for a large piece, so $153–360 is a healthy retail margin, not an impossible price. The $11,490 machine is the capital cost, amortized across thousands of sales (that shop shows 19
