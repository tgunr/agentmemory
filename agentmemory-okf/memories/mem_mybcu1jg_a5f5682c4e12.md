---
type: Fact
title: # Merge follow-up questions into /project-new skill

source: hermes
session_id: 
description: # Merge follow-up questions into /project-new skill

source: hermes
session_id: local-bb50979761962936b10c0969dcef2edc4a205ee79085d633d4eaebe959a979c7
resource: hermes://session/local-bb50979761962936
resource: agentmemory://memory/mem_mybcu1jg_a5f5682c4e12
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes"]
timestamp: 2026-12-31T09:21:30.135Z
source: agentmemory
strength: 7
---
# Content

# Merge follow-up questions into /project-new skill

source: hermes
session_id: local-bb50979761962936b10c0969dcef2edc4a205ee79085d633d4eaebe959a979c7
resource: hermes://session/local-bb50979761962936b10c0969dcef2edc4a205ee79085d633d4eaebe959a979c7

# Conversation

- **Session ID:** `local-bb50979761962936b10c0969dcef2edc4a205ee79085d633d4eaebe959a979c7`
- **Source:** local
- **Model:** kilo-auto/efficient
- **Started:** 2026-12-30T07:17:42Z
- **Ended:** 2026-12-30T13:18:32Z
- **Messages:** 8
- **CWD:** `/Users/davec/.hermes`
- **Tokens:** 28818 in / 4036 out

---

### 👤 User — 2026-12-30T07:17:50Z

In the /project-new skill you should add the follow on questions to the main questions so there is only one set of questions.

### 🤖 Assistant — 2026-12-30T07:18:08Z

<details><summary>Reasoning</summary>

The user wants me to look at the `project-new` skill and add follow-on questions to the main questions so there's only one set of questions. Let me load the skill first.

The skill is in autonomous-ai-agents category: "project-new: Use when creating a new project workspace."

Let me view it.

</details>

**Tool call: skill_view**

```json
{
  "name": "project-new"
}
```

### 🤖 Assistant — 2026-12-30T07:18:23Z

<details><summary>Reasoning</summary>

The user says: "In the /project-new skill you should add the follow-on questions to the main questions so there is only one set of questions."

Currently the skill has a single clarify call with questions 1–6, plus a paragraph afterwards saying: "The same applies to the free-text parts of question 1. If the reply gives only the name, send a follow-up `clarify` for the description and the existing-source location before writing the brief."

So the "follow-on questions" are the description and existing-source location that may be asked in a follow-up clarify. The user wants them folded into the main clarify call so there is only one round of questions.

So edit the skill: question 1 should split into explicit questions: project name (free-text), one-line description (free-text), existing source location (free-text / or choices). And remove the follow-up clarify instruction.

Also possibly question 6 (migration) is conditional follow-on. Hmm. "add the follow on questions to the main questions so there is only one set of questions" — the main candidates: description and existing-source follow-up. But migration is also conditional-only-ask. Could include migration as a question in the main set too (e.g., "only relevant if..."). The clarify tool has max 5 questions per call! Let me check: clarify tool schema: questions array, minItems 1, maxItems 5. So the main set can hold at most 5 questions per clarify call.

Currently the list is numbered 1..6 but item 1 bundles name+description+source. Hmm, so question count: currently the skill says "ONE clarify call" with numbered items 1-6 which is already 6 items > 5 max. So the user wants the follow-ons folded into the main questions — need to stay within 5 clarify questions.

So design: 5 questions in one clarify call:
1. Project name + description + existing source? That's a bundled free-text... The follow-on for description and existing-source would need to be part of that question text or a separate free-text question.

Better: restructure to exactly 5 questions:
1. Project name (free-text)
2. One-line description and existing source location (free-text, in one question) — hmm, two things in one. Maybe combine name+description into one free-text question, then existing source as its own.
3. Category (single-select)
4. Parent project (single-select)
5. Folder location (single-select)
6. Scaffold (single-select)
7. Migration conditional.

That's 7-8 — too many for one clarify call of 5. So need to combine. Options: combine category and scaffold? Hmm.

The instruction: "add the follow on questions to the main questions so there is only one set of questions." Perhaps the user means: fold the follow-up questions (description, existing source) into the main set — accepting maybe that the clarify has a max of 5 so combine.

Let me think about a workable 5-question set:

1. **Project details** — free-text: name, one-line description, and whether/where source files already exist (all in one free-te
