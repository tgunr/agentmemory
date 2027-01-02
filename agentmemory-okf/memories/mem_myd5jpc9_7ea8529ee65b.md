---
type: Fact
title: UV Inks for Eufy UV1 — Abacus ChatLLM session, 2026-05-27
source: abacus | sessi
description: UV Inks for Eufy UV1 — Abacus ChatLLM session, 2026-05-27
source: abacus | session: abacus:155b35bd7f | date: 2026-05-27 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chat
resource: agentmemory://memory/mem_myd5jpc9_7ea8529ee65b
tags: ["abacus", "conversation", "chatllm", "abacus-session:155b35bd7f", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:33:03.604Z
source: agentmemory
strength: 7
---
# Content

UV Inks for Eufy UV1 — Abacus ChatLLM session, 2026-05-27
source: abacus | session: abacus:155b35bd7f | date: 2026-05-27 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_4
raw: ~/data/abacus-export/raw/155b35bd7f.json | transcript: /home/davec/data/abacus-export/normalized/markdown/155b35bd7f.md
record-sha256: 3f0a7da1 1ccdcdfd dee9eb32 e343d1e8 2c639cf2 cf8e03f5 cb24f436 df0f37c0 | content-sha256: d35d2d9f 89fce6ac af36762f 8d3e11ac 2e165e64 1899ca5b dc0e9f74 da34eafd
USER [2026-05-27 18:25:11]: Which UV flexible inks can be used in the Eufy UV1 printer?

ASSISTANT [2026-05-27 18:25:35]: ### Compatible flexible ink for the Eufy UV1

Assuming you mean the **eufyMake E1 / UV Printer E1**, the compatible flexible ink appears to be:

- **eufyMake UV Ink Cartridge Kit (W Flexible)**
  - Also described as **Flexible White Ink** or **Soft White Ink**
  - Made specifically for the **eufyMake E1 UV Printer**
  - Intended for **flexible materials** like fabric, leather, banners, and other pliable surfaces  
  - Sources: [eufyMake product page](https://www.eufymake.com/products/eufymake-e1-flexible-white-uv-ink), [eufyMake inks page](https://www.eufymake.com/collections/uv-inks), [JPPlus listing](https://www.jpplus.com/eufymake-uv-flexible-white-ink-3pack-100ml-e1-printer-ea)

#### Key point
From the manufacturer’s ink page, the system lets you switch between:
- **normal/standard white ink** for rigid materials, and
- **flexible white ink** for flexible materials.  
See: [eufyMake inks page](https://www.eufymake.com/collections/uv-inks)

So the answer is basically:

- **Use eufyMake’s proprietary Flexible White UV Ink**
- I do **not** see evidence that third-party flexible UV inks are approved for the printer
- The official guidance suggests using **eufyMake-branded inks matched to the E1**

If you want, I can also make you a **material-to-ink cheat sheet** for the E1, like:
- acrylic → rigid ink
- leather → flexible ink
- canvas → depends
- tumblers → rigid or flexible depending on substrate/white layer use.

USER [2026-05-27 18:27:15]: Has anyone tried a third-party Flexible White Ink?

ASSISTANT [2026-05-27 18:27:40]: ### Short answer

**Yes — people have tried third-party ink in the eufyMake E1, but I’m not seeing solid evidence of a reliably successful third-party *Flexible White* option.**

### What I found

- There is at least one community thread specifically asking about **refilling E1 cartridges with third-party UV ink**, which suggests people are experimenting with it: [Reddit thread](https://www.reddit.com/r/eufyMakeOfficial/comments/1sw6zen/anyone_using_thirdparty_uv_ink_in_a_refilled/).
- A [Hackster article](https://www.hackster.io/news/how-to-use-third-party-ink-in-a-eufymake-e1-uv-printer-c55addf8bf38) reports that **iMakeStuff demonstrated a refill method** for using third-party ink in the E1, but it explicitly warns that:
  - it may **void warranty**
  - it may only work **“for now”**
  - the approach **may not last**
- I also found a community report where a user tried non-original ink and then had **white ink flow/blocking problems** afterward. In that thread, an official eufyMake account replied that **third-party inks aren’t compatible with the E1 UV ink system** and warned about **clogs and possible printhead damage**: [White ink issue thread](https://www.reddit.com/r/eufyMakeOfficial/comments/1s8w6bc/white_ink_issue/).
- eufyMake’s own guidance says their inks are **carefully tested and matched** to the printer, and for best results they recommend buying directly from eufyMake: [eufyMake ink FAQ](https://www.eufymake.com/collections/uv-inks).

### My read on it

What this seems to mean in practice:

- **Experimenters exist**
- **Refill hacks exist**
- But there is **not yet a clear, trusted third-party Flexible White ink “winner”** with broad positive results

So if your real question is, *“Is there a known safe third-party Flexible White ink that E1 owners are happily using?”*  
My answer would be: **not that I could verify from the sources I found.**

### Practical takeaway

If you want **lowest risk**:
- use the official [eufyMake Flexible White ink](https://www.eufymake.com/products/eufymake-e1-flexible-white-uv-ink)

If you want **lowest cost and are willing to experiment**:
- people are attempting cartridge refills
- but you should assume **higher clog risk**, **possible white-channel issues**, and **possible warranty trouble**

If you want, I can do a deeper pass and look specifically for:
1. **which third-party brand people are testing**, or  
2. **whether anyone has posted long-term results for flexible white specifically**.

USER [2026-05-27 18:29:33]: which third-party brand people are testing
anyone posted long-term results for flexible white specifically

ASSISTANT [2026-05-27 18:30:58]: ### What third-party brand people seem to be testing

From what I could verify, **there still isn’t a clearly documented, trusted third-party *Flexible White* brand for the eufyMake E1**.

What I did find:

- The best-known refill experiment is the one covered by [Hackster](https://www.hackster.io/news/how-to-use-third-party-ink-in-a-eufymake-e1-uv-printer-c55addf8bf38), based on iMakeStuff’s videos:
  - Part 1: [YouTube](https://youtu.be/Lp5-Oew2ieY?si=XRCh6ah75HFIsr5R)
  - Part 2: [YouTube](https://youtu.be/w6zSl9oz29I?si=U3_EZBM7yZdHO7rn)
- In those videos, the creator demonstrates **generic third-party UV ink refilling**, but **does not publicly identify a specific brand**.
- My video analysis found:
  - Part 1 used a generic **hard UV ink** in bulk bottles, **not a named flexible white product**
  - Part 2 still **does not reveal a brand name**, and also does **not confirm flexible white specifically**

So the most visible experimenter is testing **unnamed third-party UV ink**, not a clearly identified flexible-white brand.

The only more specific “brand/type” clue I found from community discussion was a **failed attempt** where a user said they used **“premium DTF ink 1000ml white”** marketed as **XP600 compatible** — but that is **not proper evidence of a workable flexible white UV solution**, and the thread reports white-channel problems afterward: [Reddit thread](https://www.reddit.com/r/eufyMakeOfficial/comments/1s8w6bc/white_ink_issue/).

### Has anyone posted long-term results for flexible white specifically?

**I could not verify any solid long-term results for third-party Flexible White specifically.**

What exists so far looks more like:

- **short-term proof-of-concept**
- **refill hack demonstrations**
- **ongoing experiments**
- **at least one cautionary failure case**

#### The strongest “positive” evidence is still short-term
The iMakeStuff/Hackster coverage shows that:
- the printer can run after a refill hack
- the machine can continue printing even when software estimates ink is low/empty
- there was at least one **6.5-hour print** reported in the follow-up experiment

But that is **not the same thing as long-term validation** for:
- printhead safety
- clogging risk
- adhesion consistency
- wash/flex durability
- months of reliable flexible-white use

Sources: [Hackster](https://www.hackster.io/news/how-to-use-third-party-ink-in-a-eufymake-e1-uv-printer-c55addf8bf38), [Part 1 video](https://youtu.be/Lp5-Oew2ieY?si=XRCh6ah75HFIsr5R), [Part 2 video](https://youtu.be/w6zSl9oz29I?si=U3_EZBM7yZdHO7rn)

#### The clearest user-reported outcome I found was negative
In the white-ink issue thread:
- a user said the first **3–4 prints** looked good
- then the **white ink stopped working / appeared blocked**
- the official eufyMake account replied that third-party inks aren’t compatible with the system and warned about clogging and printhead damage

Source: [Reddit thread](https://www.reddit.com/r/eufyMakeOfficial/comments/1s8w6bc/white_ink_issue/)

### Bottom line

#### Third-party brands being tested
- **Publicly visible experimenters are mostly using unnamed generic UV ink**
- I did **not** find a verified, repeatedly recommended **third-party Flexible White brand** for the E1

#### Long-term results for flexible white specifically
- **No credible long-term success record found**
- Best evidence is **short-term only**
- Community evidence currently looks **too thin to call any third-party flexible white “proven”**

If you want, I can do one more focused pass and look specifically for:
1. **YouTube/forum posts that reveal the actual ink bottle brand**, or  
2. **any reports with 30+ days / dozens of prints using third-party flexible white**.
