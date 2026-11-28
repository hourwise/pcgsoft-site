# pcgsoft-site: worker rules

You are working on the PCGsoft company website: a static, dependency-free site (HTML, CSS, one JS
module). It deploys to Cloudflare Pages from the generated `public/` folder.

## Layout
- Pages are hand-written `index.html` files: `/`, `projects/`, `products/*`, `open-source/*`,
  `creative/*`, `web-client-work/*`, `engineering/`, plus `404.html`.
- `assets/styles.css` holds all styling, and `assets/site.js` renders project cards from
  `data/projects.json`.
- `docs/`, `scripts/`, `tests/` and `.github/` are internal and never deployed.
- `npm run build` validates the site and writes `public/`. Never edit `public/` by hand.

## Checks
- `npm run build`, then `npm run public:test`. Both must pass before and after any change.
- Serve the build locally with `cd public && python3 -m http.server 8765`.

## Rules
- Write only inside your WORK_DIR, and only to the files your PACKET.md allows.
- Never commit, push, deploy or run wrangler.
- Never open, print or copy `.env*` files, tokens or credentials.
- Don't fetch external websites. List external links instead of checking them.
- Don't install npm packages. Playwright is optional; if `require('playwright')` fails, skip the
  screenshots and say so in the receipt.
- Don't invent facts about projects, clients or Phil. If something is unknown, write `UNKNOWN`
  and add it to the questions list.
- Write the receipt at `.task/RECEIPT.md`. It needs a summary, the commands you ran with their
  results quoted verbatim, the files you wrote and any open questions.
