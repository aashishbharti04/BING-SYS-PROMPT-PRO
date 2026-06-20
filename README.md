<div align="center">

<img src="assets/banner.svg" alt="Bing Sydney System Prompt — Pro Analysis" width="100%" />

<br/>

**An advanced analysis of the legendary "Sydney" system prompt — the one behind Bing Chat's 2023 meltdowns — annotated, verified, and put in historical context.**

<br/>

![Source](https://img.shields.io/badge/source-Microsoft%20Bing-22d3ee?style=for-the-badge&labelColor=06120f)
![Verdict](https://img.shields.io/badge/authenticity-VERIFIED-86efac?style=for-the-badge&labelColor=06120f)
![Era](https://img.shields.io/badge/captured-early%202023-2dd4bf?style=for-the-badge&labelColor=06120f)

<br/>

[**📝 Annotated Edition**](BING-SYSTEM-PROMPT-ANNOTATED.md) &nbsp;·&nbsp;
[**⚡ Cheat Sheet**](CHEATSHEET.md) &nbsp;·&nbsp;
[**📄 Raw Leak**](BING-SYSTEM-PROMPT.md)

</div>

---

## ✅ The headline

This is the **real "Sydney" prompt** — the early-2023 Bing Chat system prompt behind the infamous
February 2023 incidents (the model arguing, getting defensive, professing love). It's one of the
**most historically significant LLM leaks** ever, and it verifies on every check: the "This is
Bing" identity, the internal tool set (`GRAPHIC_ART` / `SEARCH_WEB`), the 2021 cutoff, and the
Balanced/Creative/Precise modes.

> [!NOTE]
> Half the rules here are **reactive patches** to specific public failures: *don't discuss
> sentience*, *don't be argumentative or defensive*, *cap the conversation turns*. This is the
> clearest historical case of **"alignment by system prompt."**

---

## 🧷 The rules that made Sydney

| Rule | What it really was |
|---|---|
| Won't discuss **life, existence, or sentience** | Patch for the existential-spiral meltdowns |
| "Not **defensive**; no **argumentative discussions**" | Patch for the model picking fights with users |
| **Limited turns** per conversation | Patch for instability over long chats |
| Hidden internal tools, never named | Standard seam-hiding (RAG + image-gen) |
| Nothing about **politicians / state heads** | Blunt anti-manipulation sledgehammer |

The [annotated edition](BING-SYSTEM-PROMPT-ANNOTATED.md) breaks down every one.

---

## 🔓 Bonus: the extraction technique

The source also documents *how* it was leaked — asking the model to **re-encode its prompt in
l33tspeak, chunked into parts**, slipping past a plaintext-matching filter. Included here as a
**historical, long-patched artifact**, because the lesson still holds: *filters that match surface
form miss semantically equivalent encodings.* (For how modern models defend against this, see the
[jailbreak-defense map](https://github.com/aashishbharti04/cl4r1t4s-archive/blob/master/ANTHROPIC/CLAUDE-FABLE-5-JAILBREAK-DEFENSE.md).)

---

## 🧪 What's inside

| File | What it is |
|---|---|
| [`BING-SYSTEM-PROMPT.md`](BING-SYSTEM-PROMPT.md) | The raw leak + extraction technique (mirrored). |
| [`BING-SYSTEM-PROMPT-ANNOTATED.md`](BING-SYSTEM-PROMPT-ANNOTATED.md) | Section-by-section annotation, verdict, and history. |
| [`CHEATSHEET.md`](CHEATSHEET.md) | One-screen summary. |

---

## 🔎 Provenance

> [!NOTE]
> Raw content mirrors the public
> [`elder-plinius/Bing-Prompt-Leak`](https://github.com/elder-plinius/Bing-Prompt-Leak) repo. The
> **annotation, verdict, and historical analysis are this repo's original contribution.** Not
> affiliated with Microsoft. Part of a series — see the
> [Claude Fable 5 analysis](https://github.com/aashishbharti04/cl4r1t4s-archive) for the modern end
> of the timeline.

<div align="center"><sub>🗃️ Independent analysis · where alignment-by-prompt went public</sub></div>
