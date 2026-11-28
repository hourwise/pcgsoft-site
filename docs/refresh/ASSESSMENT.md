# PCGsoft site refresh: first assessment

Written 2026-11-28 by Claude, the cloud session supervising this work. It's based on a local
build of `main` at `c088c8d`, a read of every page's text, and desktop and phone screenshots.
Rodney (PCG-R1) and Nellie (PCG-N1) will add a page-by-page audit and copy drafts. Codex's
handover on planned features is still to come.

## Summary
The site is well built under the hood:
- the build and tests are clean;
- the pages are accessible and fast;
- no JavaScript is needed to read anything.

The problem is the audience. It reads as if it were written for search crawlers and auditors,
not for a person deciding whether to hire Phil:
- the hero stats count "public project records" and "source-linked projects";
- cards end in "Source" links;
- "authority", "governed" and "evidence" appear all over.

Visually, it's one dark navy page repeated: the same cyan card grid in every section, with no
photos, screenshots or faces.

## What looks unfinished
| # | Issue | Where |
|---|---|---|
| 1 | The Engineering page is an empty holding page ("intentionally lightly populated until…") but sits in the main nav | `engineering/index.html` |
| 2 | Web & Client Work (3 pages, the only paid client work) isn't in the nav, the footer or the homepage | `web-client-work/` |
| 3 | Amped Up is still marked "public launch pending; deployment not verified", but it went live on 27 Nov | `web-client-work/amped-up-music-promotions/`, `data/projects.json` |
| 4 | No project page has a screenshot or image, so every product is described but never shown | all detail pages |
| 5 | Several thin summaries, e.g. Vestigia: "A creative game project in early development." | `data/projects.json`, `creative/*` |
| 6 | Hedged, inward-looking copy on product pages, e.g. HourWise EU: "a public repository exists… its relationship to the current product source has not been confirmed, so it is not presented as the implementation authority here" | `products/hourwise-eu/` and others |
| 7 | No `og:image`, so links shared on LinkedIn, WhatsApp or Slack show a bare card | every page |
| 8 | Contact is mailto links only: no form and no "what happens next" | homepage `#contact` |
| 9 | No About page. Phil appears in two sentences, with no photo, background or story | homepage `#about` |
| 10 | The homepage is about 8,600px long on a phone: six services, three projects, four AI components, two creative cards, four process steps, about and contact | `index.html` |
| 11 | The README still describes the local-only branch `codex/pcgsoft-aeo-hub` | `README.md` |

## Why it feels cold
- **Copy:** it's written for crawlers. The hero stats are counts of records. The headings are
  slogans ("Public explanations, public boundaries."), and the trust section names the Greek-myth
  components before saying what they do for anyone.
- **Colour:** one hue family, navy plus cyan. Gold appears only on the creative cards, and green
  only on status pills.
- **Type:** a system font stack, with monospace uppercase eyebrows everywhere. It reads like a
  terminal.
- **Imagery:** none. The only illustration is an abstract node diagram labelled
  "workflow / evidence / authority".
- **People:** no face, no client names on the homepage, no quotes, no outcomes.

## Direction I'd suggest (for Phil to choose)
1. **Lead with people and outcomes.** Name the people the work is for (drivers, fleet managers,
   gig promoters, events organisers, parents) and what changed for them. Move the AI and
   open-source material one level down, as "The lab".
2. **Make it lighter, then add colour.** Use a warm light theme by default, keeping dark as an
   option. Give each strand its own accent: transport in teal, client sites in coral, creative in
   gold or violet, and the lab in cyan. The site already has the strands; colour would make them
   visible.
3. **Show the work.** Add a real screenshot or phone mockup to every product and client page.
   Lead the homepage with a "Recent work" strip (LVRC Events, Amped Up, HourWise) instead of the
   counts.
4. **Use a characterful display face.** Add one webfont for headings, keep body text on the system
   stack, and drop monospace eyebrows except on the lab pages.
5. **Restructure the nav.** Use Work (client and products) · Lab (open source and engineering) ·
   Creative · About · Contact. Merge Engineering into Lab until it has articles.
6. **Add a short About page with a photo,** covering why PCGsoft exists and Phil's operational
   background.
7. **Add a contact form.** Cloudflare Pages Functions plus Resend, the same stack as Amped Up
   (needs Phil's OK).

## Keep
- The no-dependency static build, its validation and the deployment-boundary tests.
- Honest status labels. They become friendlier with plainer words ("Early days", "In
  testing", "Live").
- The `data/projects.json` registry and `llms.txt`. Crawler-facing detail can stay in metadata and
  `llms.txt` without dominating the visible copy.

## Sequence
1. Rodney's PCG-R1 audit and Nellie's PCG-N1 copy drafts (report only).
2. Codex's handover on planned features. Merge it into this list.
3. Phil picks a direction: colour, light or dark, nav, and voice ("we" or "I").
4. Fix the facts first, as one small PR: Amped Up status, Web & Client Work in the nav, README.
5. Visual refresh: tokens, type, and the homepage restructure.
6. Copy pass page by page from Nellie's drafts, then add screenshots and an `og:image`.
