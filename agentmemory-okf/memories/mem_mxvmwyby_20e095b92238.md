---
type: Fact
title: # Use new Amazon skill and provide credentials

source: hermes
session_id: local
description: # Use new Amazon skill and provide credentials

source: hermes
session_id: local-8fe367c83d5985223f84db34d4940fad8f68d7aa3242bbed390b3166f4bef526
resource: hermes://session/local-8fe367c83d5985223f84d
resource: agentmemory://memory/mem_mxvmwyby_20e095b92238
tags: ["okf", "okf-hermes", "hermes", "/home/davec"]
timestamp: 2026-12-20T09:19:26.549Z
source: agentmemory
strength: 7
---
# Content

# Use new Amazon skill and provide credentials

source: hermes
session_id: local-8fe367c83d5985223f84db34d4940fad8f68d7aa3242bbed390b3166f4bef526
resource: hermes://session/local-8fe367c83d5985223f84db34d4940fad8f68d7aa3242bbed390b3166f4bef526

# Conversation

- **Session ID:** `local-8fe367c83d5985223f84db34d4940fad8f68d7aa3242bbed390b3166f4bef526`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-19T13:31:45Z
- **Ended:** 2026-12-19T13:37:05Z
- **Messages:** 10
- **CWD:** `/home/davec`
- **Tokens:** 30538 in / 1794 out

---

### 👤 User — 2026-12-19T13:32:02Z

How do I use the new amazon skill, where do you need the credentials?

### 🤖 Assistant — 2026-12-19T13:32:35Z

<details><summary>Reasoning</summary>

rt1.prd1.d/GUzfsc9NNo8J/tUDDs1gl+COvukY/ioInDh8EO7LWPkJr9wezp6DmkmtZLXkYqYVjcgDzmf9pcimGyIJll3D8o0ci9Jvc6T6flDJ0biR/u0uABVTisQuTOf60m16KCCL6SxLpG/8hO37xAy/dSOwKs7BDfcbj5HBIJx9T6PZ6othCWCUe2CCk3gkjwFMl2bed4

</details>

**Tool call: skill_view**

```json
{
  "name": "amazon-access"
}
```

### 🤖 Assistant — 2026-12-19T13:32:38Z

<details><summary>Reasoning</summary>

rt1.prd1.OaJJ60J14wazbqN+qvmdpm5FEyDmb5cw2DUlE9ApDmVzJfzlArICMivwHe2qGXsF2VcTdsKb+aJA+KV6HTF0mdx6Rr9X4WBw9pdVygfsYn3X6BkD0AGnGhVxE1g=

</details>

**Tool call: skill_view**

```json
{
  "file_path": "references/README.md",
  "name": "amazon-access"
}
```

### 🤖 Assistant — 2026-12-19T13:32:47Z

<details><summary>Reasoning</summary>

rt1.prd1.MISsgXNNx9zii9iNJgWuMaJ7L/QJjMjUSt9iVlntYomYjA/E3LQBociKwqwYzkaFOccGRFkUK/UeRvps5MQEhiC3FvCzbsdhptw1o1D9FGgz94NsfvDj7pXrUFqv0XK3tvfSnGu3zdgYYeZUvRMnyt26+Ogi1xakKTdDYCqV7L38QjCTjzWmZvbIWgsawUZ02zKO1cD+reHlR6UMuijT9Apz3qfBlqOFsjXeN04i/XS7NNceJSWeQOT4sXOkoxxrewufqzfbQAGvdvCf2zfD3VwC23d+gok4RMCAxV31E1eHYBOoYCEuZLxf3Yw0WX5LSPFIIp29Afm7WpUbnc1qwgyYzVQ0f3A00ph8b5o+ZHwXz1/2H6uf6P39vLF+51a/PCIucHF6DxDZ0THzUNaFXiAcPBezOot2vDM/kPyxis538AcuJ2kep45geA2T/9glFwLIUL5nxx1jLhNwdR+u2m5setLG30X6KD+HUGP391yOhbsF1pvFWgBKRc+pNtagDZtrzUobC3VQduu1APFLKwMXYTFCLZTsp2Li+HSMTmNt1t1ikw4ooNMsV52b2arjAEzpKVdFhrDtlmo5MOHJt2G0tE+2sh90vIpquTP6CuTB6yEIoe5IT6KyNfx3J5Lhmiggrm/5CUoHxIC6QzDRDSP0KaiQPpHrZPRoadH0m8G5zH1hcKROhfetBbbdJ2dMZU3g+JXbHaDJo+OKB5eSTwHjZku5BxB5HKGus6cX0YjN7P8yr9vCBJOO0+nf15CX2yG4vTPhrSmj+IiGfu/7APSUgL9IEnARIKaNuxhX2RmOcz5xf3Lic2VPywUe9h4+CNwykpHkFO2TxmgCFrfyV+iXvCrY+Z1xa6goywfTvAjHlFqcXtmu0YvyIfJ3EVfTO4TAqs99OCdyI8YYrpvXz+qg3uhGjl20pNYN+iVGGMLeRQ8Mpyr5QVLsjKVelrCmzfyFBT3UtsaOttNp7HRW0mra3uCJtJSvOvvHEwHfGpiZQEES9EbSHI17rBCp1Kx/4Ql/KZEH/E++XBTQU0sRZRA8HVPZ7+CDRzOjtfYzhTDD9g==

</details>

**Tool call: terminal**

```json
{
  "command": "ls -la /home/davec/.hermes/skills/integrations/amazon-access/ 2>/dev/null; echo ---; find /home/davec/.hermes/skills/integrations/amazon-access -maxdepth 3 | head -50; echo ---; ls ~/.venvs/ 2>/dev/null; echo ---; ls ~/.hermes/amazon-access/ 2>/dev/null; echo ---; which secret-tool; ls ~/sources 2>/dev/null | head"
}
```

### 🤖 Assistant — 2026-12-19T13:32:57Z

<details><summary>Reasoning</summary>

rt1.prd1.vzMhTG1ufm4DhMiarl88Q8COWczhvP2U/l5dnKRbELYXjCCZheV84rEF3m0pSkJdIL2o8V8hb8x1Vy2Z8Rva6rVRwKVqzMCqJQBPFZe5OgqxbC/Cu9Dh5y5PCMrFB16VbFE69qy42dzqAV6Iv6WX3NKQcwHDBCKPGV6WgT1VaEJdABYVeP43SCln3AhCgf6SqMSLmgXpSr4BmPcP3pvLIREBZP3nHWVF9NUUNAXjRDW8bWr1EY5Z9cBlFijDH6pr6tYhy4Lt4NHE9kDziAwYZuUrWwBddWA2Z8E+wf+evgF9YHF3idIZosu+/5iweTkt96NxuvOGaHLxi/8MEjGPvMWCTN4kZWaG33XCKxydNSPtDhy6V43z5agl/355SRQCjL8w7dRuDugnIX9GMP2BKAW7jEHhTvwJ58kT7rTT2KyX2CTStC2HnSMTVggFn52oo+AlTXbezyY9opku8CLdZRMWowQjVtFfm0lUCOimUHor4RfMsz4TXAJCZE8DJMNQQ3fyvLDfUSXiwp/93elNAbbuzcI67Eu8pKAX3LtROodu8BA/5njO45tKbTqjLALFelODEb2kiOF7FormYgbpKrjnYpRTg8b1MUvVCr+Dokm3oGHdKVmPsLJLqKH0tdznMfwKU04J09lbUxpFJ2IzxwqH3qsx/6mMHVurgwOMvelgH6+S+oaPB08rNOl3yTCp2aTR/wZkJMd/C5ahBDCwAKKyeYHd0XacEomUCZpTMz9MFzT1AMYntznGUavrVAim3513JomImbV8PjppAflSQZqyYimdP93nLGNyNL2fW78jPOMuiVNxTpGHP7g18RHrXSQUSF/R9tRCTwAs7ZFgc7cKMQ5P+aTg0TlVLGxiFwoLaUn8ZsvHLD59O7WlnL78dDH2sjvuSAISm5Fin9Z2bNgaufrEoLN47tmTkwMhAnzsuQjhZp/zbwo3g+iwmZKBbEMmsiG7y/QNLiyytv12/KLQIdNqUJ8lqXQhzaY7T2uPJm5uZ8U5HApYHuMhSK1Z7z1swo5byN8eIS21JlYBbE3JBNBgrnfk96fyaSEDuWp0hfUm4SEUBIs4JqxlzeDGYe2Yr89+vQWthJzf8/hC/fzxhUe+rdafprStDjOxL7vGU3L7psB3cbtyLvPmPVngcGws/tEeZ+tEugj+UBIu0JfOY9yL8u1XKJkxo945IkVnHFvuzFDPPq8BXfCWvO4o02PcXG6eE2OdFZSuO1kYCS7e3AM
