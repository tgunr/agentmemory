---
type: Fact
title: # Fix Hermes Desktop upgrade failure

source: hermes
session_id: local-cf1117555
description: # Fix Hermes Desktop upgrade failure

source: hermes
session_id: local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45
resource: hermes://session/local-cf11175556aba1ccf9d6c6e71f9a145
resource: agentmemory://memory/mem_mxln7y1i_0c61ad936beb
tags: ["okf", "okf-hermes", "hermes", "/Users/davec"]
timestamp: 2026-12-13T09:30:17.781Z
source: agentmemory
strength: 7
---
# Content

# Fix Hermes Desktop upgrade failure

source: hermes
session_id: local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45
resource: hermes://session/local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45

# Conversation

- **Session ID:** `local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45`
- **Source:** local
- **Model:** subq-savant-latest
- **Started:** 2026-12-12T18:49:03Z
- **Ended:** 2026-12-13T00:51:07Z
- **Messages:** 21
- **CWD:** `/Users/davec`
- **Tokens:** 50411 in / 4676 out

---

### 👤 User — 2026-12-12T18:49:30Z

hermes desktop tried to upgrade and is failing

### 🤖 Assistant — 2026-12-12T18:49:38Z

<details><summary>Reasoning</summary>

rt1.0.u5rU8yRKs9eTnecuzEcISDxoEUJHrAuq0P37GJpdydIUdpUK2TrL4ML9JUkpALtcVMw+r/Hzwc9JUqjSgPD9F8fHqlnA7JX9DYXx7t71w2FdVufAdBDvzu9XrNB+U/DRiVFPnNXAZkGjNe1EWO0sh8qf5fm3ShrUN1X7TIODmcktldnik4nZA+j2UPv8RM0G8abgKuCVElk/WcXHne98N4P4ACA5SchuR4V+zO/SruFpO8c8VRKG1ivb5su0Ln7rmE8qbnW1rOh4qVkZhjzOhNN9shMWDlXb1eH3udnkns3QQyZFj7nxDz2xthiyjYq+Joc+lZ3+itj0sZyukd4rd1ClZ1WCZzQpsxgCPR3lSqSXpgxgvVjGuUC4YewNCpeSS6eVVlg36NzrnJ4SXGvX7XLYs/+ne9tvVWwTeJ1nHxAO7xefrCofuEbwFbFZpnWeb/wW3irVXxtDMZOl

</details>

**Tool call: skill_view**

```json
{
  "name": "hermes-desktop"
}
```

**Tool call: terminal**

```json
{
  "command": "ls -la ~/Library/Application\\ Support/hermes* 2>/dev/null; ls -d ~/Library/Caches/hermes* 2>/dev/null; ls -la ~/.hermes/hermes-agent/apps/desktop/release 2>/dev/null | head -20; hermes --version 2>/dev/null"
}
```

### 🤖 Assistant — 2026-12-12T18:49:44Z

<details><summary>Reasoning</summary>

rt1.0.whEVS5Hpw6lt663g0XK19XsjZYxLyxu75sCnBy5ZFtCgQibz4BUn/pvFc4/+mwkoasvyS+aeg8hpdz2W+SOcGlfUcgoblOL4ebpPW68lvKSTiF63DF+Gtea6JhvUPpLGSMx2G/Q+wISSp2zfMQeZKzoaXSuG2ro6qmJX3LGglD/przPFSJuBw9EFdOOCGIchSndaAXhbBBsnJZBPN8QA13HgJ774X44MtSXVSHVHVLLrC4MkAeoH6yynvWrAhG6ZKQYepA1bPEE2BkkqvwSXJKO0GIc+B81bIIxMk70hR5mypNUjnDkczkXC55PKgmklUEZG/HxEuzbvJmBTAw38U+zs+TkC3uloz6zHS0S6oc1W3dwJhHfehGa77MlQ07wsNLKxR3PqI2osdQ2dHSsJpK5AFPYwu8MSCilf4TuzbWK1SL531XVlOalr7MzysJNLDzxbLnWN8DjlGcQNvCbwKxR7ylg9MairPuibkRHzRlg3Oma3Arpsfs3t8pzHB0AsJTeZHesAuqHsDiC/gaicXbSllSgkvBvJmuQVNexcZ0eQjOeqK5MbEbXCf7zaJwqNLtLoPH9FAcqvQvfFmXip57qK2UtJkF1WxCCjKoSo+zJUKYIm2wM=

</details>

**Tool call: terminal**

```json
{
  "command": "ls -la ~/.hermes/logs/ | tail -20; echo ---; ls -la ~/.hermes/.hermes-update-in-progress 2>/dev/null; echo --- UPDATELOG; tail -60 ~/.hermes/logs/update.log 2>/dev/null; echo --- DESKTOPLOG; tail -40 ~/.hermes/logs/desktop.log 2>/dev/null"
}
```

### 🤖 Assistant — 2026-12-12T18:49:48Z

<details><summary>Reasoning</summary>

rt1.0.rmsKsjLXztpOeav/gq8olNmmpMKIOOtpdwi8tkqyK0NyHrCAF1HJBjHdGFTFom1wymINTPA0BPp9j9JPiX8eKZzeUxXuAEiHLAyNOktzKuEYtlMnYHxAlGUSDDxVKFjX8OTF/WBTTgLPRDk1hO54Wi9Mxv60vpbniwudNu9yZKaDWSxK5AT4bgogJX0ZXYUzgzZlJZATC6Tmq1VgZ2amr4M+rkQ+diPqRQ12pk2JGVOm7cKjjn1Eh6BIEohOl0FKqWvLsUhfIjGfEnZaM3+n9Nc5q2ljaNk5z9Dim5epkV5HvpZoNoj1SBIynTREV8PPoVtYd0o5bR570M2DeWyR/eC9jaddZRYP+E0AVKzBmNrkcNcEalQZkvgBebwaGOZQmsbZ5vk/WfrhfqQDl7Tk8ethKdv/AQyzLwaZpjvKOqiZP+kVO3/sTy7cZFQM+NLTR6MINtIyRY/FQbM3QI+5eZd/EZN1ww2rMUItVGgWGcEnsH3CfqmCEKvq682ck2qfTOlEYtDduSCKebjfRyfjhaN7hwSqU0M9UkMDEKo/JpV5me6mF0okc49ZurvOfjyRozbOOZs5SvP58tysciKWPSIZRk5w9HVq4riuOD3RnWZGaofJRJD6AKWqEHHalke/MxkIHE3vqtVFHu9oZLL+8fzaQIruDR5rtIEf1ZbriGNy16t5I4w47CSGA8uUcXbVzVpN2UaEFD2AooxYocJclh7lWdXV0BaRpXLLOf2J9a0nNrfzDEvcAsKZ99Qjr5EwPBYqzXFD0eRnHoocni/5wCCk0L0KLG565+P4dkGBA2IoTA==

</details>

**Tool call: terminal**

```json
{
  "command": "cat ~/.hermes/.hermes-update-in-progress; echo; echo --- PID11416; ps -p 11416 -o pid,etime,command 2>/dev/null | cut -c1-400; echo --- ERRORS; grep -niE \"error|fail|traceback|exit code|fatal\" ~/.hermes/logs/update.log | tail -40"
}
```

### 🤖 Assistant — 2026-12-12T18:49:53Z

<details><summary>Reasoning</summary>

rt1.0.EkGlhCpdAuADHhmHKn6EAT2SWTf/aCMMEAGfbViKtit0xZhffhsMyaH3yM9PndX2Wc/m8pUpz7+E5J1TyF+wrXDav2afPsMXoEWCXB/NjTnXRFA1qhEhfScChtfhjGhiAgzX2qVYSzkIEaRMuGPOlviNwoCXt2WNCATjjlSmilTVvM3TRIYvb/2O2hNa87BfLEd+K4dMsycUTBbUMs/aRymf/dawzKHyM9Av19sEnFUqk6GyN/hhSARVM93vAYz5PLrKgtvV9Adm4U3eSyGwfCgwnahFlGZWWLpWMIv/z1PLf/y1gYNyvvCIkQkTcKjxRcR4Q+GTyBe54MaMwZoQnG+5ek1owfbEkary9ZoKKAWiDSSGu8+vqB9IewfdFWsMwu4e9Def
