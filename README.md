# TOK essay expedition

A free, step-by-step guide for IB Theory of Knowledge students writing the May 2027 essay. It runs in any browser, needs no sign-in and no AI, and saves each student's notes in their own browser.

**Live site:** https://maweweje-source.github.io/tok-essay/ (or the new address after a transfer)

## What is in it

Eight stations: the rules, how it is marked, the six titles, unpacking the title and introduction, the planning sheet, building body paragraphs (six layers), the conclusion, and a final check with a draft scanner. Students can upload a Word (.docx) or text file, drag it in, or paste their draft. There is also an AOK field guide, a teacher-meeting log, an AI-feedback prompt and a library of links.

Everything is in one file: `index.html`.

## How to change it (no coding needed)

1. Open `index.html` in this repository and click the pencil icon (Edit this file).
2. Press Ctrl+F (Cmd+F on Mac) and search for `EDIT HERE`. Under it are the lists that hold the content:
   - `TITLES` – the six prescribed titles, their AOK rules and the key words students tap
   - `BANDS` – the IB mark bands
   - `LAYERS` – the six paragraph layers and their sentence starters
   - `AOKX` – example leads for each area of knowledge
   - `PLAN` – the planning sheet boxes
   - `CHECK` – the final checklist
   - `LIB` – library links: `['Title','https://web address','Short description','icon']` (icon is one of `ib`, `book`, `web`, `search`, `ref`)
3. Change only the words inside quote marks. Keep the quote marks, commas and brackets.
4. Section headings and paragraphs are plain text further up the file: search for the words you want to change.
5. Click **Commit changes**. The live site updates within a minute or two.

If something breaks, open the **History** of `index.html`, pick the last good version and restore it.

## For a new exam session

Update `TITLES` with the new six titles, AOK rules (`req`: `art`, `his`, `hum`, `nat`, `mat`) and key-word questions, and search for `May 2027` to change the session name.

## Ownership

To hand the site to someone else: **Settings → General → Transfer ownership** (to their GitHub account or a school organisation), or **Settings → Collaborators → Add people** to let them edit while you keep it. After a transfer, switch Pages back on under **Settings → Pages** (branch `main`, folder `/ (root)`).

Built from the school's TOK Field Notebook and the IB TOK assessment instrument (first assessment 2022).
