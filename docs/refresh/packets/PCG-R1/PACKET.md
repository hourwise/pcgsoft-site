# PCG-R1: what is unfinished on pcgsoft.co.uk (report only)

**Worker:** Rodney
**Worktree:** `~/Projects/pcgsoft-worker` (a standalone clone of `hourwise/pcgsoft-site`, branch `main`)
**Receipt:** `.task/RECEIPT.md`. Main output: `.task/AUDIT-UNFINISHED.md`.

## Why
Phil thinks the site is unfinished and wants to refresh it. Before any redesign, we need a full
list of what is stale, thin, broken, orphaned or placeholder, page by page, so the rebuild
fixes the real gaps.

## Do
1. Run `npm run build` and `npm run public:test`. Quote the summary lines.
2. For every HTML page in `public/`, record:
   - its path and its `<h1>`;
   - its visible word count (strip tags, scripts and the shared header and footer);
   - the "Last reviewed" date, if the page shows one;
   - its status label, and whether that label matches `data/projects.json`;
   - whether it has a live link, a source link, both or neither;
   - whether it has any image or screenshot of the actual project (the shared logo doesn't count).
3. Flag these, with file and line for each:
   - **Placeholder or holding text:** for example "intentionally lightly populated", "future-facing",
     "not confirmed", "pending", "under construction", or a summary under 60 characters.
   - **Stale facts.** Known current facts:
     - Amped Up Music Promotions went **live on 2026-11-27** at ampedupmusicpromo.co.uk.
     - The site README still names the branch `codex/pcgsoft-aeo-hub`.
     - List anything else that reads as dated.
   - **Orphans:** pages that the main nav, the footer and the homepage can't reach. Check
     `web-client-work/` in particular.
   - **Internal link problems:** every `href` starting with `/` must resolve to a file in
     `public/`. List external links in a separate table without fetching them.
   - **Metadata gaps:** missing `og:image`, missing `description`, and duplicate titles.
   - **Repetition:** sentences or phrases used word-for-word on three or more pages.
4. If Playwright loads, screenshot the homepage at 1366 and 390 wide into `.task/shots/` and note
   any layout problems: overflow, cramped text, or very long scrolls. The homepage is about
   8,600px tall on a phone.
5. End the report with a ranked list of the **top 15 fixes**. Give each one a size (S/M/L) and say
   whether it is a copy, design, content or technical fix.

## Acceptance
- `.task/AUDIT-UNFINISHED.md` has a table covering all 37 pages, the flag sections and the
  top-15 list.
- The receipt quotes the build and public:test summary lines verbatim.
- `git status --porcelain` shows nothing outside `.task/` and `public/`.

## Allowed files
`.task/**` only. This is a report: change no source files.
