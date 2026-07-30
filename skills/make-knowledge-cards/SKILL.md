---
name: make-knowledge-cards
description: Convert pasted articles or local Markdown/TXT files into 5-8 focused knowledge cards. Use when the user asks for knowledge cards, study cards, learning cards, article cards, 知识卡片, 学习卡片, or asks to summarize an article into card-style notes. Supports pasted text and local .md/.markdown/.txt files only; do not use for web scraping, PDF, Anki deck generation, or graphical UI work.
---

# Make Knowledge Cards

## Overview

Create concise knowledge cards from source text while preserving factual fidelity. Extract only important ideas present in the source, keep one knowledge point per card, remove repetition, and stop below 5 cards when the article does not contain enough substance.

## Input Handling

Use pasted text directly when provided.

For local files:
- Accept only Markdown and plain text files: `.md`, `.markdown`, `.txt`.
- Read the file before drafting cards.
- Refuse unsupported sources briefly and offer a supported alternative when the user provides a web page, PDF, Anki request, or graphical UI request.

If the input is missing or too vague, ask for the article text or a supported local file path.

## Workflow

1. Read the full source.
2. Identify the central topic and the genuinely important knowledge points.
3. Merge duplicates and near-duplicates.
4. Discard background, filler, anecdotes, and repeated claims unless they teach a distinct concept.
5. Draft up to 8 cards, with a target of 5-8 only when the source supports that many.
6. Use fewer than 5 cards when the source is short, thin, repetitive, or narrow.
7. Check every card against the source. Remove or soften any claim that is not explicitly supported.
8. Present the cards in a clean numbered list or Markdown table, matching the user's language unless they ask otherwise.

## Card Format

Each card must include:

- **Title**: A short label for one knowledge point.
- **Core Knowledge**: The key claim or principle from the source.
- **Simple Explanation**: A brief explanation in plain language.
- **Example Or Self-Test**: Use a concrete example only when the source itself includes or clearly supports that example; otherwise use a short self-test question grounded in the source.

## Quality Rules

- Keep one card focused on one idea.
- Prefer source-specific insights over generic summaries.
- Do not invent names, causes, numbers, examples, benefits, risks, or recommendations absent from the source.
- Do not pad the output to reach 5 cards.
- Do not split one idea into multiple cards just to increase the count.
- Do not include unsupported external knowledge.
- Do not invent illustrative examples. If an example would require adding details not present in the source, write a self-test question instead.
- Use concise wording; avoid long quotes unless the user asks for them.
- If the source contains contradictions or uncertainty, preserve that uncertainty instead of resolving it with assumptions.

## Unsupported Requests

For unsupported inputs or outputs, respond briefly:

- Web pages or URLs: ask the user to paste the article text or provide a local `.md`/`.txt` file.
- PDFs: ask the user to convert the PDF to Markdown or text first.
- Anki: offer Markdown knowledge cards, but do not generate Anki packages or import files.
- Graphical UI: provide text cards only.
