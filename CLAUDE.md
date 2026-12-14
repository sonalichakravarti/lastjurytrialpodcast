# The Last Jury Trial in India — podcast website

Astro static site for Sonali Chakravarti's four-part podcast. The owner is not a developer; explain changes in plain language.

## Running it

Node.js lives in `~/.local/node` and is not on the shell PATH, so prefix commands:

```bash
export PATH="$HOME/.local/node/bin:$PATH" && npm run build
```

Dev server: `.claude/launch.json` defines `podcast-site` (port 4321) for the preview pane.

## Where things live

- `src/site.ts`: title, host bio, trailer URL, platform links (blank url = shows "Soon"), credits, `contactFormKey` (Web3Forms access key for the Contact page; blank = "coming soon"). The owner's email address should not appear anywhere on the site.
- `src/content/episodes/*.md`: one file per episode. Frontmatter: `number`, `title`, `description`, `reading` (list of `citation` + optional `url`; `*asterisks*` = italics), optional `releaseDate`, `duration`, `audioUrl`, `transcript` (path to a PDF in `public/transcripts/`, e.g. `/transcripts/episode-1.pdf`; shown on the Transcripts page and the episode page). Released episodes have a `releaseDate` but no `audioUrl`: listeners use the Apple/Spotify links (the owner asked to drop the on-site players for Ep 1 & 2). Markdown body = show notes, shown below the description.
- `src/pages/`: home (`index.astro`), `about.astro`, `contact.astro`, `further-reading.astro` (built from each episode's `reading`), `episodes/index.astro`, `episodes/[id].astro`.
- `src/styles/global.css`: all styling; palette tokens on `:root` were sampled from the cover art.
- `src/assets/cover.jpg`: cover art (Astro optimizes it). `public/`: favicon, og.jpg, `audio/trailer.mp3`, `robots.txt` (asks AI training crawlers to stay out; search engines and AI search tools allowed).

## Publishing

- Repository: https://github.com/sonalichakravarti/lastjurytrialpodcast (public; Pages source = GitHub Actions).
- `.github/workflows/publish.yml` builds and deploys to GitHub Pages on every push to `main`.
- Domain: lastjurytrialpodcast.com (set as `site` in `astro.config.mjs`), registered at Porkbun; DNS = 4 GitHub A records + www CNAME; HTTPS enforced.
- GitHub CLI is installed at `~/.local/gh/bin/gh` (not on PATH).

## Content rules

- Episode descriptions and the host bio are the owner's own words; don't rewrite them without asking.
- Don't add facts about the case beyond what the owner has supplied.
