---
type: Fact
title: Amateur Repeaters Near Willis — Abacus ChatLLM session, 2026-01-01
source: abacu
description: Amateur Repeaters Near Willis — Abacus ChatLLM session, 2026-01-01
source: abacus | session: abacus:1235bf5f1d | date: 2026-01-01 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_proj
resource: agentmemory://memory/mem_myd4vz5d_a3048c32e400
tags: ["abacus", "conversation", "chatllm", "abacus-session:1235bf5f1d", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:14:37.518Z
source: agentmemory
strength: 7
---
# Content

Amateur Repeaters Near Willis — Abacus ChatLLM session, 2026-01-01
source: abacus | session: abacus:1235bf5f1d | date: 2026-01-01 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_1
raw: ~/data/abacus-export/raw/1235bf5f1d.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1235bf5f1d.md
record-sha256: 55d67b29 6a4b990f 581f7585 e55a6ee0 8b11bc2f 2bea4f2f 1bc6dd7d 7932a5cf | content-sha256: 1a73a0d2 baccfac8 03372944 edaea1e6 6db77296 a4d9ff8a 96537cf0 ad9f68b2
USER [2026-01-01 20:04:24]: What amateur repeaters can be located near Willis Texas 2 m, 440, 1.2cm?

ASSISTANT [2026-01-01 20:04:41]: Here are the amateur repeaters listed **at or very near Willis, Texas**, by band, based on the current RepeaterBook entry for Willis ([RepeaterBook – Willis, TX](https://www.repeaterbook.com/repeaters/location_search.php?state_id=48&type=city&loc=Willis)).

### 2 m (144–148 MHz)
I don’t see a 2‑meter machine listed in RepeaterBook *in* Willis itself. Closest 2 m repeaters are in nearby cities (Conroe, etc.), but not with a Willis city listing. If you want, I can pull nearby Conroe/The Woodlands 2 m machines next.

### 220 / 1¼ m (since you mentioned 1.2 “cm”, I’ll include this too)
There **is** a 220 MHz machine in Willis proper:

- **224.240 MHz – WA5EOC**
  - Offset: `-` (standard 1.6 MHz 220‑band offset → input 222.640 MHz)
  - PL/CTCSS: **103.5 Hz**
  - Location: **Willis, Montgomery County**
  - Use: **OPEN**
  - Modes: **FM, EchoLink**
  - Status: **On‑air** 🟢  
  - [Details on RepeaterBook – Willis page](https://www.repeaterbook.com/repeaters/location_search.php?state_id=48&type=city&loc=Willis)

### 440 / 70 cm (420–450 MHz)

RepeaterBook shows **two UHF machines** at/near Willis:

1. **441.675 MHz – KB5ASW**
   - Offset: `+` (standard 5 MHz → input 446.675 MHz)
   - PL/CTCSS: **114.8 Hz**
   - Location: **Willis, Lake Conroe (Montgomery County)**
   - Use: **OPEN**
   - Modes: **FM, AllStar, EchoLink**
   - Status: **On‑air** 🟢  
   - [In Willis listing](https://www.repeaterbook.com/repeaters/location_search.php?state_id=48&type=city&loc=Willis)

2. **442.625 MHz – W5JSC**
   - Offset: `+` (input 447.625 MHz)
   - PL/CTCSS: **156.7 Hz**
   - Location: **Willis, Montgomery County**
   - Use: **OPEN**
   - Modes: **FM**
   - Status: **On‑air** 🟢  
   - [In Willis listing](https://www.repeaterbook.com/repeaters/location_search.php?state_id=48&type=city&loc=Willis)

### 1.2 GHz / 23 cm (around 1.2 GHz)

You wrote “**1.2cm**”; the common ham band there is actually **1.2 GHz / 23 cm (1240–1300 MHz)**. I don’t see any **23 cm (1.2 GHz)** repeaters listed directly under Willis in RepeaterBook. There may be 1.2 GHz machines in the broader Houston area, but they are not tagged specifically to Willis.

If you truly meant “1.2 cm” as in a microwave band (like 24 GHz), there generally won’t be standard FM voice repeaters there—those are usually experimental or point‑to‑point links, and not in the big public databases.

---

### Next steps

If you’d like, I can:

1. Pull **nearby 2 m and 70 cm repeaters** within, say, 25–50 miles of Willis (Conroe, The Woodlands, North Houston) with PL tones and modes; or  
2. Help you **program a specific handheld/mobile** (Yaesu/Icom/Kenwood/etc.) with these frequencies and tones.

Tell me your rig model and how far from Willis/Lake Conroe you’ll normally operate, and I’ll tailor a small repeater programming list.
