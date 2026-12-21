---
type: Fact
title: # Identify PID 2223979

source: hermes
session_id: local-88047ff0337716de66ec3d6
description: # Identify PID 2223979

source: hermes
session_id: local-88047ff0337716de66ec3d64c1a89f3e572d8e3c3f8f4618df716adc47375de6
resource: hermes://session/local-88047ff0337716de66ec3d64c1a89f3e572d8e3c3f8f4
resource: agentmemory://memory/mem_mxub2021_805ae3177bbf
tags: ["okf", "okf-hermes", "hermes", "/home/davec/.startup"]
timestamp: 2026-12-19T10:59:40.039Z
source: agentmemory
strength: 7
---
# Content

# Identify PID 2223979

source: hermes
session_id: local-88047ff0337716de66ec3d64c1a89f3e572d8e3c3f8f4618df716adc47375de6
resource: hermes://session/local-88047ff0337716de66ec3d64c1a89f3e572d8e3c3f8f4618df716adc47375de6

# Conversation

- **Session ID:** `local-88047ff0337716de66ec3d64c1a89f3e572d8e3c3f8f4618df716adc47375de6`
- **Source:** local
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-18T13:54:00Z
- **Ended:** 2026-12-18T14:03:29Z
- **Messages:** 4
- **CWD:** `/home/davec/.startup`
- **Tokens:** 27453 in / 453 out

---

### 👤 User — 2026-12-18T13:54:23Z

what is PID 2223979

### 🤖 Assistant — 2026-12-18T13:54:39Z

<details><summary>Reasoning</summary>

rt1.prd1.uij/LBuZZDXXhUDctApZO/0ItYBH5dWnfdwsoLenXfbgHLYiVBFUxI27O+y12H+n8sKXAzV5LTIjWZ5PL0g6+XhJ3G1HWV5y3xJ51y2540MDHCU/8zWMYT2z9rv/HcmTa361prlFBbqFkA0+E5synUgvXjQqHqULU+UpXy6gYAgFYF3u7Dwt3Eb6gW3rA1i//te76406onGZmEyyF3ZgydyyI6fipUD4ivxBR9Fb2H83u/glXEaUm4ZiFh/LvKyxQ4iEXSvN82yaEKrhxGk6He6Vcsg74oA=

</details>

**Tool call: terminal**

```json
{
  "command": "ps -o pid,ppid,user,etime,rss,cmd -p 2223979 2>&1; echo \"---\"; ls -l /proc/2223979/cwd /proc/2223979/exe 2>&1"
}
```

### 🤖 Assistant — 2026-12-18T13:55:08Z

<details><summary>Reasoning</summary>

rt1.prd1.6D0QkcLoamkRSoJKgCKcu+irCPO3AABZ7BFZ/eQeDWsbqqSVrIbRmqVeEqaD+zlFdmu01Rd7+9ElRYrZfY6ZnXzHW93+hUU2q32tmC2Vbb07VaDnnHaqv+h2lcCAgWKAntCr8iVZxkhMDnzhyWkLX4pDeyk506NHvZ0dt6/JNfqCPqUdooHKKPmiBlR1hLxEv0FoHfEbAA9Zv+8fv1Xf1GZCJ1f4K7vYdZ86i9eIdhplGty72GXMVDexfO51HwStzP4d5L0hJIJSFMal+ZGDodG09/taRdGeuxxtU/XYw6V0gCFNFI+VFizGRNiUSFW2sAn5y4JpYbMyymIleYCrAsIqOXv3pFebUKVQ7JcF8sEdmYbL+ImpAEZJmAdS82k93iqJL24QrF+WTOl5Jeo00+BOrdXhZrSzeygVjU3Nd3O0VnOccwUdwQesj9hVGyETV5IoR1+jRP7HmHBcGskD49ts3lFYQm3dGXFkXYQZaHb2JjhDi/gIxwkctFdnHi0/3b5ajHkpiQ4sG0ZPNZo6nyRXh3c62BVAQFw7ZQ==

</details>

PID 2223979 is a **Hermes server process** — specifically:

```
python3 (Hermes runtime) serve --isolated --host 127.0.0.1 --port 0 \
  --ssh-session-token-file ~/.hermes/desktop-ssh/cc65f741.../3141588252df1bca.token \
  --ssh-owner-nonce 3141588252df1bca
```

- **Owner:** `davec`, parent PID 1 (daemonized/orphaned, not tied to a shell)
- **Age / memory:** ~6 minutes old, ~365 MB RSS
- **What it does:** it's the Hermes agent backend spawned for a Desktop-over-SSH session (`--isolated`, ephemeral port, token-authenticated). It's very likely the process serving *this* conversation, since I'm running in the TUI over SSH.

Nothing suspicious — it's a normal Hermes runtime, not some stray leftover.
