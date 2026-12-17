---
type: Fact
title: # Write Google business description

source: hermes
session_id: local-4f15641842
description: # Write Google business description

source: hermes
session_id: local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57
resource: hermes://session/local-4f15641842da7cc4d137988a526f1268
resource: agentmemory://memory/mem_mxpz48nj_b4f5422bae6f
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/Documents/Hermes"]
timestamp: 2026-12-16T10:14:24.601Z
source: agentmemory
strength: 7
---
# Content

# Write Google business description

source: hermes
session_id: local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57
resource: hermes://session/local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57

# Conversation

- **Session ID:** `local-4f15641842da7cc4d137988a526f126850c6c2efb31765537c7ad1614c608a57`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T20:15:12Z
- **Messages:** 451
- **CWD:** `/Users/davec/Documents/Hermes`
- **Tokens:** 426065 in / 68138 out

---

### 👤 User — 2026-12-15T20:15:14Z

I need a nice business description for the business profile on Google

### 🤖 Assistant — 2026-12-15T20:15:30Z

**Tool call: clarify**

```json
{
  "questions": [
    {
      "question": "Which business is this Google Business Profile for, and what does it do? (Paste anything you have: services, audience, location, what makes it different.)",
      "choices": [
        "Carlton Crafted",
        "Something else (tell me below)"
      ]
    }
  ]
}
```

### 🤖 Assistant — 2026-12-15T20:15:51Z

**Tool call: skill_view**

```json
{
  "name": "carltoncrafted-website"
}
```

### 🤖 Assistant — 2026-12-15T20:16:12Z

Here's a description built from what Carlton Crafted actually does (750-character limit on Google Business Profiles):

**Primary (≈660 chars):**

> Carlton Crafted designs and makes personalized wood and acrylic goods, hand-finished in Texas. We combine laser engraving and cutting, CNC carving, UV printing and epoxy inlay to produce custom wall art, signs, kitchen boards, drinkware, pet portraits, gift boxes, ornaments and Texas-themed designs. Every piece is made to order, so names, dates, photos, logos and recipes can be built right in. Whether you're after a housewarming sign, a wedding gift, a memorial piece or something for your shop's front counter, we take an idea from sketch to finished piece. Send a message with what you have in mind and we'll work out the details together.

**Shorter alternative (≈320 chars):**

> Carlton Crafted is a Texas maker of personalized wood and acrylic goods: custom wall art, signs, kitchen boards, drinkware, pet portraits, gift boxes and ornaments. Laser engraving, CNC carving, UV printing and epoxy inlay, all made to order, so names, dates, photos and logos can be built right in.

Two notes on Google's rules: keep the description free of URLs, prices, and special offers (it gets rejected), and the business name/city already appear on the profile, so the text focuses on what you make and who it's for.

If you want a different angle (e.g. leading with "custom gifts" instead of the craft processes), tell me the customer you most want to attract and I'll tune it.

### 👤 User — 2026-12-15T20:17:06Z

its Christmas, so the gift angle should be mentioned

### 🤖 Assistant — 2026-12-15T20:17:18Z

Christmas-gift angle, same facts (750-char limit):

**Seasonal primary (≈700 chars):**

> Carlton Crafted designs and makes personalized wood and acrylic gifts, hand-finished in Texas. We combine laser engraving and cutting, CNC carving, UV printing and epoxy inlay to produce custom wall art, signs, kitchen boards, drinkware, pet portraits, gift boxes, ornaments and Texas-themed designs. Everything is made to order, so names, dates, photos, logos and even a family recipe can be built right in. If you're shopping for Christmas, this is the place for a one-of-a-kind gift: a personalized ornament for the tree, a carved sign for the new house, a board with a family name, or a memorial piece for someone you miss. Send a message with your idea and deadline, and we'll make something nobody else has under the tree.

**Short seasonal alternative (≈330 chars):**

> Carlton Crafted is a Texas maker of personalized wood and acrylic gifts: custom ornaments, signs, kitchen boards, drinkware, pet portraits and gift boxes. Laser engraving, CNC carving, UV printing and epoxy inlay, all made to order, so names, dates, photos and logos are built right in. Order early for Christmas.

One practical caution: order cutoffs and shipping promises go stale (Google also rejects prices and offers in the description), so the text says "send a message with your idea and deadline" instead of nam
