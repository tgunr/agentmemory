---
type: Fact
title: Creating Etsy Listings Programmatically — Abacus ChatLLM session, 2026-03-19
sou
description: Creating Etsy Listings Programmatically — Abacus ChatLLM session, 2026-03-19
source: abacus | session: abacus:e10bd4167 | date: 2026-03-19 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | ab
resource: agentmemory://memory/mem_myd58g3s_d1fc7eaa6776
tags: ["abacus", "conversation", "chatllm", "abacus-session:e10bd4167", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:24:18.463Z
source: agentmemory
strength: 7
---
# Content

Creating Etsy Listings Programmatically — Abacus ChatLLM session, 2026-03-19
source: abacus | session: abacus:e10bd4167 | date: 2026-03-19 | messages: 6
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, CLAUDE_V4_6_SONNET_LOW, OPENAI_GPT5_4
raw: ~/data/abacus-export/raw/e10bd4167.json | transcript: /home/davec/data/abacus-export/normalized/markdown/e10bd4167.md
record-sha256: ef3499f7 09bc27dc b6bcb5c0 45ad4688 a2ef7d34 123060a4 e1cda35f 56d228cf | content-sha256: 7a9ad892 92b935e6 b7e4c4a6 4a847a9a ce1b5426 13be3d8b 5ead5150 534c8e06
USER [2026-03-19 14:12:56]: Is there a way to programmatically create an Etsy listing?

ASSISTANT [2026-03-19 14:13:09]: Yes! Etsy provides an official API that allows you to programmatically create listings. Here's a quick overview:

### Etsy Open API v3

**Getting Started:**
1. Create an Etsy developer account at [developers.etsy.com](https://developers.etsy.com)
2. Register your app to get an **API key**
3. Implement OAuth 2.0 for user authentication

**Key Endpoint:**
```
POST https://openapi.etsy.com/v3/application/shops/{shop_id}/listings
```

**Required fields:**
- `quantity` – number of items available
- `title` – listing title
- `description` – listing description
- `price` – item price
- `who_made` – e.g., `"i_did"`, `"someone_else"`, `"collective"`
- `when_made` – e.g., `"made_to_order"`, `"2020_2024"`
- `taxonomy_id` – category ID for the listing

**Example (Python):**

```python
import requests

url = "https://openapi.etsy.com/v3/application/shops/{shop_id}/listings"
headers = {
    "x-api-key": "YOUR_API_KEY",
    "Authorization": "Bearer YOUR_OAUTH_TOKEN",
    "Content-Type": "application/json"
}
payload = {
    "quantity": 10,
    "title": "Handmade Ceramic Mug",
    "description": "A beautiful handmade ceramic mug.",
    "price": 25.00,
    "who_made": "i_did",
    "when_made": "made_to_order",
    "taxonomy_id": 1
}

response = requests.post(url, json=payload, headers=headers)
print(response.json())
```

**Key Notes:**
- You need **OAuth 2.0** with the `listings_w` scope to create listings
- New listings are created as **drafts** by default — you need to set `state` to `"active"` or activate them separately
- To add images, use a separate endpoint: `POST /listings/{listing_id}/images`

**Docs:** [Etsy API v3 Reference](https://developers.etsy.com/documentation/reference)

Would you like help with the OAuth flow or any other part of the integration?

USER [2026-03-19 14:15:05]: What are some Etsy applications available for the Mac OS?

ASSISTANT [2026-03-19 14:15:22]: ### Etsy apps on macOS

If you mean **official Etsy apps for Mac**, the web results suggest:

- **There is not a native Etsy consumer Mac app**. An Apple Community answer states that on Mac, Etsy is accessed through a web browser like Safari rather than a Mac app: [Apple Community](https://discussions.apple.com/thread/254704793).
- Etsy’s own app download page highlights only **iPhone and Android** apps, not a macOS app: [Etsy Mobile](https://www.etsy.com/mobile).
- Etsy community discussion also indicates **there isn’t a desktop app** for sellers: [Etsy Community](https://community.etsy.com/t5/Technical-Issues/New-Seller-App/td-p/142216955).

### So what can you use on a Mac?

On macOS, people generally use:

- **Etsy in a browser** via [Etsy.com](https://www.etsy.com)
- **Seller tools for creating products/listing assets**, such as:
  - **Swift Publisher for Mac** for designing printables and graphics to sell on Etsy: [Swift Publisher article](https://www.swiftpublisher.com/useful-articles/make-money-on-etsy-with-swift-publisher-for-mac)

### Practical answer

If your goal is to **shop or manage an Etsy store on a Mac**, the main option is:
- use Etsy through **Safari, Chrome, or another browser**

If you want, I can also give you:
1. a list of **best Mac apps for Etsy sellers** (design, inventory, photos, bookkeeping), or  
2. a list of **official Etsy seller tools vs third-party tools**.

USER [2026-03-19 14:16:54]: I have an inventory of many images and designs that can be printed on my UV printer or carved with a CNC router or built with a 3D printer. I need to have an application that can go through these images and files and create listings for them. This would be a good use case for an Etsy application.

ASSISTANT [2026-03-19 14:17:00]: Please click the below button to continue the conversation in DeepAgent

[redirected to DeepAgent a11763f81: Last User messages: I have an inventory of many images and designs that can be printed on my UV printer or carved with a CNC router or built with a 3D printer. I need to have an application that can go through these images and files and create listings for them. This would be a good use case for an Etsy application.

Summary of the conversation: User wants an application that can process many imag]
