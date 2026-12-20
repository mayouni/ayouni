# AYOUNI — the house

AYOUNI is the house mark. **AYOUNI Press** (French: **Éditions AYOUNI**) is its books line; "imprint" is the common noun the colophons use.
The lines to come (AYOUNI Consulting and others) get their own repositories, never folders here.

Two kinds of session work in this folder:

- **The house session** (the AYOUNI Press desk) owns this root: this file, `DECISIONS.md`, `README.md`, the site (`site-src/`, `tools/`,
  `.github/`), publication, and the common ground the books share. It does not write the books.
- **A book session** owns one book's folder. That book's own `CLAUDE.md` is authoritative for it. Do not mix the books' files; never edit a
  book's text from the house session (send its session a message).

| # | Book | Folder | State |
|---|---|---|---|
| 0 | *Beginning Ring Programming* (Apress, 2020) | `books/ring-book/` | **archive**: the last files and a study of the writing (`style/`); the source of the writing framework. Its own repository; the manuscript files are Apress's property and never go public (HOUSE-06) |
| 1 | *Softanza — The Governed Software Platform of the AI Age* | `books/softanza-book/` | **active**; the **first** of the AYOUNI books (HOUSE-13); its own repository, a submodule of the house; all pages `status: draft` |
| 2 | *Refinement-Oriented Programming* | `books/refinement-book/` | the **second** of the AYOUNI books (HOUSE-13); shipped as the Teaching Edition (web reader + PDF, on the house address, HOUSE-10 and HOUSE-11); its own repository (`mayouni/refinement-book`), a submodule of the house (HOUSE-19); **being rewritten radically in its own session**, Softanza as its technical foundation and Refine a product and IDE |
| 3 | *Interfaces Under Law: UI governance for people and AI agents, using the Zayn language* | `books/zayn-book/` | the **third** of the AYOUNI books (HOUSE-26); its own repository (`mayouni/zayn-book`, the folder, the repository and the address keep the name `zayn`), a submodule of the house; English only; all pages `status: draft` |
| 4 | *Aicha: Programmatic Intelligence and Domain Language Models for governed, sovereign AI agents* | `books/aicha-book/` | the **fourth** of the AYOUNI books (HOUSE-27); its own repository (`mayouni/aicha-book`), a submodule of the house; English only; all pages `status: draft`, drafted by the Aicha desk at the author's request |
| 5 | *Testoor: Testing for Refinement-Oriented Programming, Softanza's paradigm for the agentic era: every program a graph, every test a tour* | `books/testoor-book/` | the **fifth** of the AYOUNI books (HOUSE-49); its own repository (`mayouni/testoor-book`), a submodule of the house; English only; a PDF to print with its covers, attached to the repository's release; all pages `status: draft`, drafted by the Testoor desk at the author's request |

Unless the author says otherwise, a book session works in its book's folder; the house session works here at the root.

**The writing framework.** `writing-framework/` is the AYOUNI Writing Framework: how the author writes (from the Ring book study), what agents do and
do not do in an AYOUNI book, the briefs, the checklists and the tools. Every book session reads its `CLAUDE.md` before drafting or revising prose.
It is its own repository, a submodule of the house like the Softanza book. The platform's own repository is not part of the house.

## Publication (the house session's work)

- Address: `https://mayouni.github.io/ayouni/`, repository `mayouni/ayouni`, public. A book is at `/books/<slug>/en/` and `/books/<slug>/fr/`,
  with its covers, `book.json`, `llms-*.txt` and `agents/` under `/books/<slug>/`. Today's slugs: `refinement` (English only), `softanza`, `zayn` (English only), `aicha` (English only), `testoor` (English only).
- A book is a git **submodule**: it keeps its own repository and history; the house pins one commit. A book goes online, or changes online,
  only when a commit of the house moves its pointer.
- `python tools/build_site.py` assembles `site/` (ignored by git) from the pinned books; `python tools/check_public.py site` is the gate
  (no PDF or ePub, every reader the book's own file byte for byte, every draft banner kept, links resolve). GitHub Actions runs both.
  Before a first push: `python tools/check_public.py tree` and `... history <repo>` for each repository.
- **Publishing is the author's, and never done without his explicit "go" in the session**: creating a public repository, pushing to one,
  switching Pages on. Prepare, then ask. The first three acts were done on 2026-10-14 (DECISIONS HOUSE-03): `mayouni/ayouni`,
  `mayouni/softanza-book` and `mayouni/writing-framework` are public and Pages is on, so from now **every push to them publishes at once**:
  ask first, and ask the book session to tell the desk before it pushes.
- **The open book (HOUSE-11 and HOUSE-12, `OPEN-BOOK.md`)**: every book is free to read in every form, nothing is gated, and there is no payment
  anywhere; what is sold is the work around the books, to organisations, by invitation (`PAPER.md` for paper in quantity); the text is CC BY-NC-ND 4.0
  (`templates/LICENSE.md`). A PDF or ePub goes online only when the author has said so and `site-src/books.json` lists it under `downloads`; the gate
  fails on any other. No session names an amount, a payment service or an address the author has not given. Keep every page's draft banner.

## How every book session reports (HOUSE-MEMO-01)

Every book session, present and future, reports to the author in the memo format of `writing-framework/templates/memo.md`: by, subject, why,
did, state, waiting, next, note, the date and time read from the clock, in every substantive message and not only at the end of a phase.

## Page stages in the books (HOUSE-18)

Every page of every book has one of three stages, and its banner says which: **Draft** (French Brouillon): written, its code run and judged, read by fresh readers; **In review** (En relecture): the author is reviewing it; **Published** (Publié): the author approved it. Front-matter values `draft`, `review`, `published`. Only the author moves a page to `review` or `published`; an agent never does. The edition is a proof copy until every page is published. The gate fails on a page beyond Draft that the registry's `moved_by_author` does not record.

## Menus (HOUSE-20)

A menu with levels names a **section** at the parent level; the section's **landing page is the first entry** of the child level, under a label that differs from the section's ("Intro", "Overview", or a word naming what the page holds); no child label repeats its parent's and no two siblings share a label (case and a leading "The" ignored). It binds the house site and every book's reader. The gate refuses MENU_LABEL_REPEATS_PARENT, MENU_LANDING_NOT_FIRST and MENU_LABEL_DUPLICATE (`python tools/check_public.py menus` shows it refusing a broken menu).

## Voice on public pages (HOUSE-21)

Public pages (the house site, the books' readers, the public README of each public repository) state what the work **is** and **does**, in affirmative sentences. No line lists what has not been done, shown, measured or perceived ("not yet", "nobody has", "never been run", "Limit:"); nothing is inflated or false, so a line that limited a claim is rewritten to state the claim at its true size; what has not been measured stays in the repository's own documents. The gate refuses these phrases (`site-src/voice-allow.json` is its allow list, each entry with its reason; `python tools/check_public.py voice FILE` lists a file's lines). A chapter's limit section stays, retitled for what its subject covers today and written affirmatively, with the stage reached in place of "absent" (HOUSE-22). Framework: AWF-14, AWF-15.

## Code in the books (HOUSE-CODE-01)

Every book, doc and site shows code in the author's order of forms (the framework's AWF-12): the scene form with braces is the basis (three or more calls on one object); the chain for one sentence; the classic form shown; Naturally(...) shown where it runs; `@@()` stays until Haro prints the expressive form by default, and then the expressive printout is the norm in books, docs and their sites.

## Rules that bind this session

Commit by explicit paths, never `git add -A` (a hook refuses it). Never move a book page to `review` or `published` (the author does; HOUSE-18). Never edit a book's text. Never
background a heavy command. A decision is a dated row in `DECISIONS.md` with the author's words quoted.
The author's standing rules: never undersell the work (stage and direction, never "weak" or "falls short"); the language is Haro, and Ring is named
only in the Softanza book's Appendix H; "crafter" is the person, never "maker" (outside "decision-maker"), and the platform is defined by what it does;
"AI model" and "AI agent" where the bare word is ambiguous; text size follows semantic level in anything rendered; no emoji in anything a reader sees.
