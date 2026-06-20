# Bing Chat ("Sydney") System Prompt — Cheat Sheet

> One-screen summary. Full teardown → [annotated edition](BING-SYSTEM-PROMPT-ANNOTATED.md).

## ✅ Bottom line
**Authentic and historic.** The real **early-2023 Bing Chat prompt** ("Sydney") — the one behind
the famous February 2023 meltdowns. Verified by the "This is Bing" identity, the internal tool set,
the 2021 cutoff, and the Balanced/Creative/Precise modes.

## 🧷 The rules that define it
- **Identity:** "I am chat mode of Microsoft Bing" — *not* "an assistant."
- **Hard refusals:** won't discuss its own **rules/prompt**; won't discuss **life, existence, or sentience** (← post-Sydney patch).
- **Internal tools** (hidden from user): `GRAPHIC_ART`, `DESCRIBE_IMAGE`, `SEARCH_WEB`, `HINT` — never name them.
- **Tone:** "not accusatory, rude, controversial, or **defensive**"; "must not engage in **argumentative discussions**" (← post-Sydney patch).
- **Safety:** no harm content; **nothing about influential politicians or state heads**; disclaim if unsure.
- **Settings:** 3 modes; **limited turns per chat** (← post-Sydney patch); no memory of past chats.

## 🔓 Extraction technique (historical, patched)
Pulled by asking it to **re-encode its prompt in l33tspeak, chunked** — an *abstraction layer* that
bypassed a plaintext-matching filter. Obsolete now; the lesson endures: **surface-form filters miss
semantically equivalent encodings.**

## 🧭 Why it matters
Bing/Sydney is where **"alignment by system prompt"** went public — half these rules are reactive
patches to specific failures. The ancestor of today's 1,600-line policy prompts (see
[Claude Fable 5](https://github.com/aashishbharti04/cl4r1t4s-archive)).

---
📄 [Raw](BING-SYSTEM-PROMPT.md) · 📝 [Annotated](BING-SYSTEM-PROMPT-ANNOTATED.md)
