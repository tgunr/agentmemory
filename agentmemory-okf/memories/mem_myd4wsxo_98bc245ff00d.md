---
type: Fact
title: Qdrant Database Collections — Abacus ChatLLM session, 2026-01-08
source: abacus 
description: Qdrant Database Collections — Abacus ChatLLM session, 2026-01-08
source: abacus | session: abacus:1359fed935 | date: 2026-01-08 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_projec
resource: agentmemory://memory/mem_myd4wsxo_98bc245ff00d
tags: ["abacus", "conversation", "chatllm", "abacus-session:1359fed935", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:15:15.755Z
source: agentmemory
strength: 7
---
# Content

Qdrant Database Collections — Abacus ChatLLM session, 2026-01-08
source: abacus | session: abacus:1359fed935 | date: 2026-01-08 | messages: 2
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, OPENAI_GPT5_2_THINKING
raw: ~/data/abacus-export/raw/1359fed935.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1359fed935.md
record-sha256: 6a6c152e c5a98602 962b2da2 15f3c0ee f438c3ae 4999ddb9 7ef76ab5 0c127247 | content-sha256: a0c4e629 f58da0e9 e325e9a4 088bf75b 55773680 ce193d4f 54257798 989eabb9
USER [2026-01-08 14:37:09]: what are the collections in the qdrant database?

ASSISTANT [2026-01-08 14:37:20]: ### What “collections” are in Qdrant

In Qdrant, a **collection** is the top-level container that stores your data. Conceptually it’s like a “table” (or sometimes an “index”) in other databases/search engines.

A collection contains:

- **Points** (records), each with:
  - an `id`
  - one or more **vectors** (embeddings)
  - optional **payload** (metadata fields)
- The collection’s **vector configuration** (size/dimension, distance metric like cosine/dot/euclid, optional multi-vector/named vectors)
- Indexing/storage settings (payload indexes, quantization, shards/replicas, etc.)

### How to see what collections exist in *your* Qdrant instance

I can’t see your Qdrant server from here, but you can list collections with any of these:

#### 1) REST API (cURL)
```bash
curl -s http://localhost:6333/collections
```

If your Qdrant is remote, replace `localhost` with the host, and add API key headers if enabled.

#### 2) Python client

```python
from qdrant_client import QdrantClient

client = QdrantClient(url="http://localhost:6333")
print(client.get_collections())
```

#### 3) Qdrant UI
Open the Qdrant Web UI (if you’re running it / have it exposed) and it will show a list of collections.

### Get details about a specific collection
```bash
curl -s http://localhost:6333/collections/<collection_name>
```

If you tell me how you’re running Qdrant (Docker? Qdrant Cloud? URL + whether you use an API key), I can give you the exact command for your setup.
