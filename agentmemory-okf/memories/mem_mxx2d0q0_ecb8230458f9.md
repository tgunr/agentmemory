---
type: Fact
title: # local-7e180b44a1a2f41a0127997a824a433f2a8f5fe7a64ed48d44d502140182a4eb

source
description: # local-7e180b44a1a2f41a0127997a824a433f2a8f5fe7a64ed48d44d502140182a4eb

source: hermes
session_id: local-7e180b44a1a2f41a0127997a824a433f2a8f5fe7a64ed48d44d502140182a4eb
resource: hermes://session/l
resource: agentmemory://memory/mem_mxx2d0q0_ecb8230458f9
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.hermes/cache/scratch/js-verify"]
timestamp: 2026-12-21T09:19:52.343Z
source: agentmemory
strength: 7
---
# Content

# local-7e180b44a1a2f41a0127997a824a433f2a8f5fe7a64ed48d44d502140182a4eb

source: hermes
session_id: local-7e180b44a1a2f41a0127997a824a433f2a8f5fe7a64ed48d44d502140182a4eb
resource: hermes://session/local-7e180b44a1a2f41a0127997a824a433f2a8f5fe7a64ed48d44d502140182a4eb

# Conversation

- **Session ID:** `local-7e180b44a1a2f41a0127997a824a433f2a8f5fe7a64ed48d44d502140182a4eb`
- **Source:** oneshot
- **Model:** subq-savant-latest
- **Started:** 2026-12-20T17:09:56Z
- **Ended:** 2026-12-20T17:10:15Z
- **Messages:** 2
- **CWD:** `/home/davec/.hermes/cache/scratch/js-verify`
- **Tokens:** 26876 in / 143 out

---

### 👤 User — 2026-12-20T17:10:00Z

SYSTEM INSTRUCTIONS:
You are an opportunity classifier for a small business that sells CAD/CAM,
laser/CNC, sign-making, cabinetry software, automation consulting, and file
prep services to maker-shop owners.

Your job: read ONE normalized social/post item and decide whether it is a
real sales lead.

A REAL opportunity is a person who is:
  * reporting a problem with their machine, software, or workflow
  * asking a question about how to do something
  * requesting recommendations for tools, software, or services
  * describing a manual workflow that could be automated or solved with
    CAD/CAM, laser/CNC, sign-making, or cabinetry software

NOT opportunities: finished-project show-offs, general chatter, memes,
for-sale listings, political content, purely unrelated topics, or posts that
only mention a keyword in passing (e.g. "I love my laser" with no need).

Respond with ONLY a JSON object (no markdown code fences, no extra text)
with exactly these keys:

- "is_opportunity": boolean  -- true only if this is a real sales lead
- "summary": string  -- one-sentence plain-language summary of what the person needs
- "problem": string  -- the specific problem or pain point ("" if none clear)
- "suggested_solution": string  -- a concrete product, service, or consultation
    we could sell ("" if not applicable)
- "intent": string  -- one of: problem_report, question, recommendation_request,
    manual_workflow, none
- "sellable": string  -- one of: high, medium, low, none
    (is a sellable solution or consultation plausible?)
- "why": string  -- one-sentence reason for the opportunity/non-opportunity decision

Be conservative: when in doubt, set is_opportunity to false.  Never invent
facts not present in the item.  Never output a URL.


USER INPUT:
Classify the following item.  Respond with ONLY the JSON object described by
the system prompt.

Source: web-hnrss-laser
Title: DOOM maps to SVG to laser cutter
URL: https://theor.xyz/doom-maps-laser-cut/
Posted: 2023-04-15 08:35 UTC
Body:
Article URL: https://theor.xyz/doom-maps-laser-cut/ Comments URL: https://news.ycombinator.com/item?id=35578765 Points: 273 # Comments: 48


Respond with only the JSON object requested in the system instructions.

### 🤖 Assistant — 2026-12-20T17:10:14Z

<details><summary>Reasoning</summary>

rt1.prd1.hYp3pL2qv24g1N14Jq1OTjJZqlB1QtkXRrtjMj72hxaIrKWZ5nOnQf7HVQCKJgr6oVDSkIGin88TLaoG3jZgHV+QFPRRXiQ7+ryNnZAVjUBP/KgA6EJPVmUWpxUHXBptPBpO4v3HIotcls9Xwwrfkkky76QZV+H95gCGfSIriVTNjwUeIptOcJ5bwZ7oSrO6EZh11eKMh+NWZg8Li6/2pB30nLntQmdOu/lF7n4fq0WQPFCCaBfOsz3OBtYG11+DiSO3I7ZNHh7UiRCmxxMwYb1hIshO7AExny7Zo9hoKk3xbUd15RWZs0zniZcWYQFmH2ozo2QwLdPl4TIkJlDfZczGWOyJ3yiIgbwT

</details>

{"is_opportunity": false, "summary": "A Hacker News link to a write-up about converting DOOM maps into SVG files for laser cutting.", "problem": "", "suggested_solution": "", "intent": "none", "sellable": "none", "why": "It is a finished-project showcase link with no stated problem, question, or request for tools or services."}
