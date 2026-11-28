# PCG-N1: voice audit and warmer rewrite drafts (report only)

**Worker:** Nellie
**Worktree:** `~/Projects/pcgsoft-nellie` (a standalone clone of `hourwise/pcgsoft-site`, branch `main`)
**Receipt:** `.task/RECEIPT.md`. Main output: `.task/COPY-REWRITE.md`.

## Why
Phil finds the site cold and technical. Much of the copy was written for AI crawlers and
auditors, so it uses words like "registry", "source trail", "public surface", "implementation
authority" and "governed". A small-business owner who lands on the homepage should understand
within ten seconds who Phil is, what he builds and why they should email him.

## Scope (keep it to these 7 files)
`index.html`, `projects/index.html`, `products/index.html`, `open-source/index.html`,
`creative/index.html`, `web-client-work/index.html`, `engineering/index.html`

## Voice to write in
- First person plural is fine ("we"), but Phil is a one-person studio, so "I" is allowed on the
  homepage About section. Pick one and use it consistently.
- Plain British English. Use short sentences and concrete nouns, such as drivers, gig promoters,
  fleet managers and parents.
- Warm and a little wry. The creative work is a strength, so let some of that personality show.
- Say who it's for and what changes for them, before saying how it's built.
- Avoid: registry, surface, authority, governed, provenance, evidence-governed, source trail,
  operational (no more than once per page), "real-world" and "practical" (no more than once
  per page).
- Don't make claims the original doesn't support: no invented clients, numbers or testimonials.
  Where a claim would help but you lack the fact, write `[FACT NEEDED: …]`.

## Do
1. For each file, list every heading, lead paragraph, card title and summary, and button label.
2. Give each page a **coldness score** from 1 (warm) to 5 (cold), with one sentence of reasoning.
3. Write a table for each page with the columns **Current**, **Proposed** and **Why**. Cover every
   heading, lead and button. For card summaries, rewrite the six service cards on the homepage
   and any summary that uses an avoided word.
4. Propose **three alternative homepage hero lines** (h1 plus a one-line lead) in different
   flavours: plain, warm and playful.
5. List the questions only Phil can answer, which would make the copy warmer and more concrete.
   For example: where he's based, his background, a client quote, or why "PCG".

## Acceptance
- `.task/COPY-REWRITE.md` covers all 7 files, with a score and a table for each.
- No proposed line uses an avoided word, unless the Why column explains the exception.
- The receipt lists the 7 files read and the number of rows proposed for each page.
- `git status --porcelain` shows nothing outside `.task/`.

## Allowed files
`.task/**` only. This is a report: change no source files.
