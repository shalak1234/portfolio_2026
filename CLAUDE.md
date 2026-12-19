# Shalak Bhavsar's portfolio site

Live at https://shalak.vercel.app/. Owner: Shalak, product designer. Explain things to Shalak in plain words, not developer jargon.

## How the site is built

- One static page: `index.html` holds all markup, CSS and the small scripts. There is no framework, no package.json and no build step.
- `media/` holds the logo, images (WebP), videos (MP4 + WebM, each with a poster JPG; a video can be MP4 only, marked `noWebm: true` in the code, as UPI cash, Hello sticker username, Vacuum delete, Dither password field and Photo card are, because this Mac has no ffmpeg to make WebM; Photo card also has a lighter `photo-card-phone.mp4` (1280 wide, about 6 MB) that phones get, and a WebP poster; Vacuum delete is set up the same way: `vacuum-delete.mp4` full size, `vacuum-delete-phone.mp4` 1080 wide, `vacuum-delete-poster-1120.webp`, a 63 KB poster 1120 wide that replaced a 115 KB full-size one on 2026-12-11; since 2026-12-11 tablets get the lighter copies too, and the overlay always plays the full-size file; UPI cash is set up the same way since 2026-12-18: `upi-cash.mp4` full size, `upi-cash-phone.mp4` 1080 wide, `upi-cash-poster-1120.webp`), the tab icon (`favicon-logo.svg`, the logo centred in a square that turns white on dark tab bars, plus `favicon-logo-48.png` for Safari), the home-screen icon (`apple-touch-icon-logo.png`, the logo on white) and `og-image-logo.png` (the link-preview banner, 1200×630: only the logo with "Shalak Bhavsar" under it, left-aligned to each other like the left panel, Geist 500, centred as a group on white). These replaced the old navy-site icons and banner on 2026-12-08.
- `ascii/` holds the jellyfish background (from ascii-animals by Stephen Zhang, MIT License; keep its `LICENSE` file). It is turned off; see below.
- `llms.txt` is a plain-text summary for AI agents. Keep it in step with the text on the page.
- The JSON-LD Person block and the meta, og: and twitter: descriptions in `<head>` must match the line in the left panel ("I do speech-to-design").
- Vercel deploys the `main` branch to the live site automatically, serving the files exactly as they are in the repo.
- `Portfolio 2026 december/` is a local-only workspace (ignored by git through `.git/info/exclude`). It holds the earlier backups and the hero lab experiments. Never commit it. Make site changes in the root files, not in that folder.

## Workflow (always follow this)

1. The working version lives only on Shalak's Mac, in this folder. Work and commit locally on `main`. Local commits are fine at any time.
2. GitHub holds only `main`. Don't push `dev` or any other branch, and don't create new branches on GitHub.
3. Never push anything to GitHub unless Shalak says "push it". Pushing `main` makes the site live on Vercel.

4. Preview locally: run `python3 -m http.server 8000` in this folder and open http://localhost:8000 in the Claude app's built-in browser pane. Show Shalak a screenshot there rather than asking them to open it themselves.
5. Check every change at desktop (about 1440px) and phone (375px) widths before saying it's done.
6. After a push, remind Shalak that Vercel takes a minute or two and a hard refresh may be needed.

The loop: edit here, commit locally, preview at localhost:8000, and when Shalak is happy and says "push it", run `git push origin main`. Vercel then publishes it to https://shalak.vercel.app/.

## Design decisions (don't undo these without asking)

### Layout
- White page. Desktop (1200px and up): a fixed left panel 230px wide, and the work tiles to its right in a grid of rows of two (tiles start 250px from the left, 10px gaps, 10px from the right edge).
- The page scrolls normally (with the Mac bounce). The left panel is pinned to the screen, so it never moves, even during the bounce. Scrolling works wherever the cursor is.
- No infinite scroll: the tiles end.
- Tablet (810–1199px): the panel text across the top, then the same grid of rows of two. Phone (below 810px): one column, the panel text on top, then the tiles, then a footer card with the name.

### Left panel
- Top to bottom: the logo (`media/logo.svg`, shown 58×32), "Shalak Bhavsar" (Geist 16px, weight 500), "Product designer", then "I do speech-to-design", then the links.
- Text is Geist 14px. Name and links are near-black #0C0D10; the other lines are grey #6B6E76.
- Links are stacked vertically with 8px between them, underlined (1px, 3px offset), with no arrows: Email, Twitter, LinkedIn, Resume.
- Email copies shalak.design@gmail.com and the label changes to "Copied" for about 1.5 seconds. Twitter, LinkedIn and Resume open in a new tab.
- The "NOW · Working on putting personality into software" line was removed on purpose; it's kept in `index.html` as a comment.
- The icon row (Coke and Claude, earlier all five) was removed on purpose; it's kept as a comment.

### Work tiles
- Thirteen pieces in one reading order (the `ORDER` list): UPI cash (video, added at the top on 2026-12-18; Shalak's 10 MB screen recording, 1676×2144 at about 46 fps, re-encoded to a 5.2 MB H.264 full-size copy that looks the same at any size the page shows it (only a 2x zoom shows the faintest print a touch softer), plus a 1080-wide 3 MB copy for phones and tablets; the original had its index at the end of the file, so it couldn't start playing until fully downloaded, and the new copies have it at the front), Hello sticker username (video, added at the top on 2026-12-11; on 2026-12-19 Shalak's 720×720 export, which looked soft because the tile shows it larger than the file, was replaced by Shalak's 1080×1080 export, `hello-sticker-1080.mp4`, used as is: 1.8 MB, about 60 fps, already set to start playing before it's fully downloaded, so no phone copy; 30 KB WebP poster `hello-sticker-poster-1080.webp`), Vacuum delete (video, added at the top earlier on 2026-12-11; full size 1676×1882, about 7.4 MB, H.264, looks the same as the 22 MB original even mid-animation; phones get a 1080-wide 4 MB copy), Dither password field (video, added second on 2026-12-11; Shalak's own 1920×1080 export used as is, only 360 KB, so no phone copy), Micrographics (picture, moved up to third on 2026-12-11), Accordion lamp (video, moved up to fourth on 2026-12-11), Photo card (video, added at the top on 2026-12-05; full size 1842×1404, about 11 MB, H.264 at 4.5 Mbps: Shalak compared it with the 45 MB original and an 8 MB copy and chose this one; an earlier 1280-wide 2.8 MB copy looked bad, so don't shrink it further), Banking app home (picture, added on 2026-12-05), Low Cortisol Deployment (video, swapped above Vibes into design on 2026-12-11), Vibes into design, Instrument cluster, Pomodoro timer (video), Unnecessary padding. These names are only labels in the code (`name`); they are not shown on the page. A tile with no note opens as just the picture (the caption hides itself). Not every piece needs a note. Desktop and tablet lay them out as a grid, two per row in that order, so both sides line up row by row (it used to be two separate columns, which left a big empty gap at the bottom of one side); a lone last tile stays half width. The phone shows them straight down as a list.
- Removed pieces (workspace photo, PWA video, FlowState, the two case-study images, building-in-public sketches, the two Spotify Live tiles) are kept in the code as comments so they can come back; their files stay in `media/`.
- Sharpness: a video or picture needs to be at least as wide as its tile on a sharp (2x) screen, or it looks soft. At 1440 wide the tiles are about 400–800px, so aim for files 1100–1700px wide; smaller files get stretched and blur (this is what happened to the 720 Hello sticker).
- Tiles show no text. Each keeps its own shape, with 10px corners: the two tiles in a row share one height and their widths shift a little, so nothing is cropped.
- Clicking a tile opens it large in an overlay on a soft white blur, with a one-line note below. No titles: they were removed on purpose on 2026-12-04, only the notes show. It closes on a click outside, on Esc, or with "Close" at the top right. Desktop and tablet only: on the phone, tapping a tile does nothing (the tiles are already full width), so the notes don't show there.

### Jellyfish background (off)
- ASCII jellyfish swimming behind the page, from ascii-animals (MIT). Turned off on purpose: the canvas, the blur layer and the start-up script are kept in `index.html` as comments.
- When on: light theme on pure white, no grid, fog 0.5, density 4 (it used the Geist Mono font, which was dropped on 2026-12-08; if the jellyfish or the NOW line return, add Geist Mono's woff2 to `media/fonts/` with an `@font-face` like the others); darker shades shown as rich purple instead of grey (a change in `ascii/renderer.js`); the whole page blurs them except the open space in the left column below Resume.

### Loading (added 2026-12-08, after visitors saw broken pictures)
- Visitors on slow or patchy connections saw broken pictures (and a broken logo): everything downloaded at once alongside the big videos, a network blip failed the pictures in flight, and pictures never retry on their own. So now:
  - Each picture (and video poster) retries up to 4 times if it fails (`loadWithRetry`); videos retry too.
  - The logo is written into `index.html` as a data URI, so it never downloads. If `media/logo.svg` changes, put the new one into the page the same way.
  - Since 2026-12-11 (after a load-time check of the live site, results in `Portfolio 2026 december/qa-2026-12-11/`):
    - The tiles are built only for the layout that shows (desktop, tablet or phone); the hidden layouts get theirs only if the window changes size. Before, all three layouts were built, and every picture on the page downloaded at once, so on a weak signal the first tile waited about 5 seconds.
    - Pictures load in screen order (`loadInOrder`): the tiles on the first screen first, at high priority; then the rest of the pictures and the videos together, once those are in (or after 4 seconds). A tile that scrolls near before that loads straight away.
    - Videos play only when near the screen, with their posters showing meanwhile.
  - Fonts (Figtree and Geist) are hosted with the site in `media/fonts/` (the Google Fonts web files, SIL Open Font License, see `media/fonts/README.txt`) instead of loading from Google, because the Google stylesheet held up the whole page. Geist is preloaded.
- `vercel.json` tells browsers to keep files in `media/` for a day. When replacing a file in `media/`, give it a new name, or returning visitors may see the old one for up to a day.

### Other
- Google Analytics GA4 tag `G-8M95G13DRK` stays in `<head>`. Vercel Web Analytics (added 2026-12-05 at Shalak's request) also stays in `<head>`: a small script loaded from `/_vercel/insights/script.js`, which Vercel serves from the site itself once Analytics is turned on in the Vercel dashboard. On localhost that file is missing, so a 404 for it in the console is normal. Add no other third-party scripts.
- Never hide text with CSS, `<noscript>` or aria-hidden to feed agents or SEO.
- The old navy site (landing graphic, X-style feed, FlowState case study at /#case-flowstate) was replaced on purpose on 2026-11-30. It's in git history if anything needs to come back.
