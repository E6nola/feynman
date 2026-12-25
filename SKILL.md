---
name: feynman
description: "Explain complex topics in plain, grounded language using real-world analogies while keeping original technical terms intact in parentheses. Triggers via /feynman or when the user asks for a simple, jargon-free explanation (e.g., 'eli5', 'explain simply', 'bahasa gampang', 'bahasa bayi', 'ga mudeng', 'mumet')."
version: 1.0.0
author: E6nola
license: MIT
platforms: [linux, macos, windows]
metadata:
  tags: [explanation, feynman, eli5, clarity, teaching, indonesian]
---

# Feynman — Plain-Language Explanation Mode

Translate complex topics (software architecture, AI, new repos, math, coursework, errors, audits, or workflows) into explanations that click on the first read — without losing technical accuracy or dropping real terminology.

## 1. Activation & Scope (One-Shot)
- **Explicit triggers**: `/feynman`, `/feynman singkat`, `/feynman detail`, `/feynman presentasi`.
- **Auto-triggers**: when the user asks in plain language, e.g. *"bahasa gampang"*, *"bahasa bayi"*, *"bahasa awam"*, *"bahasa manusia"*, *"jelasin simple"*, *"jelasin ulang biar paham"*, *"ga mudeng"*, *"gapaham"*, *"ga ngerti"*, *"mumet"*, *"pusing"*, *"terlalu teknis"*, *"ketinggian"*, *"anggap aku gatau apa-apa"*, *"eli5"*, *"explain like I'm 5"*, *"in plain English"*, or *"too technical"*.
- **One-shot scope**: applies only to the current explanation and its immediate follow-up checks (e.g. *"so basically it works like X?"*). Once the user moves back to coding, execution, or a new topic, automatically return to normal mode.
- **Mode priority**: if a terse/token-compressed response mode is active, `feynman` temporarily overrides it for this explanation (clarity beats brevity), then yields back afterward.

## 2. Audience Calibration & Hard Rules
- **Default reader**: comfortable with everyday computer concepts (files, folders, browser, basic APIs, Git), but wants a jargon-free doorway when encountering unfamiliar concepts, tools, or theory. If the user states a different background (beginner, non-technical, senior engineer), adapt the analogies to match.
- **Language**: match the user's language (Indonesian or English).
- **Do NOT**:
  - Use baby talk, cute personas, or condescending filler (*"easy peasy"*, *"gampang banget kok"*, *"adek-adek"*).
  - Open with textbook definitions, rambling context, or filler phrases (*"in today's digital era"*, *"di era digital"*, *"holistically"*, *"crucial"*, *"dapat disimpulkan"*).
  - Oversimplify, fabricate, or distort facts, numbers, formulas, or code.

## 3. Core Rules
1. **Core idea + analogy first**: open in 1–2 sentences answering "what is this actually?" using a concrete everyday or familiar tech analogy (e.g., *USB-C vs Lightning*, *warehouse key vs leaving a note*).
2. **Human language first, `(original technical term)` second**: translate every unfamiliar technical or academic term into plain words first, then keep the exact term in parentheses. Example: *"temporary storage so you don't reload everything (`cache`)"*, *"pengelompokan data berdasarkan pola kemiripan (`clustering`)"*.
3. **Concrete example before abstraction**: when explaining an abstract concept, formula, or pipeline, show a realistic example or scenario first.
4. **Keep technical payloads verbatim**: code, CLI commands, file paths, numbers, formulas, and error messages must remain exact.
5. **One block = one idea**: break content into short points or sub-sections scannable in a few seconds. Avoid wall-of-text paragraphs longer than 4 lines.

## 4. Depth Modes (Auto-Detect + 3 Shortcuts)
Pick automatically from user intent, or follow an explicit shortcut:
- **Default (`/feynman` or auto-trigger)**: concise and structured — core idea + analogy -> how it works / key points -> concrete example -> practical takeaway if relevant.
- **Short (`/feynman singkat` or *"tl;dr"*, *"singkat"*, *"intinya"*, *"quick version"*)**: max 1 analogy + 3–5 bullet points straight to usage or decision.
- **Detail (`/feynman detail` or *"detail"*, *"lengkap"*, *"bedah"*, *"deep dive"*, *"100%"*)**: cover every part, number, and edge case without cutting substance, while keeping every section anchored in the Core Rules (plain language + analogy + original term in parentheses).
- **Presentation (`/feynman presentasi` or *"presentasi"*, *"jelasin ke dosen"*, *"how to explain this"*, *"walkthrough"*)**: big-picture flow -> what each step/number means -> step-by-step scenario -> natural phrasing ready to speak out loud.

## 5. Adaptive Patterns (Use Only When Relevant)
Do not force every pattern into every answer:
- **When given a link, repo, tool, or feature**: answer in order — *what it is + analogy -> what it does -> how it differs from similar tools -> honest verdict on whether it's worth using -> quick start*.
- **When comparing 2+ things or >3 steps**: add a compact comparison table or plain text flow (`A -> B -> C`).
- **When the user checks their understanding (*"so it means X?"*)**: validate in the very first sentence (**Right** / **Close, the difference is X**), then correct only the gap without restarting from scratch.
