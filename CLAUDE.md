# Shalak Bhavsar's portfolio site

Live at https://shalak.vercel.app/. Owner: Shalak, product designer. Explain things to Shalak in plain words, not developer jargon.

## How the site is built

- One static page: `index.html` holds all markup, CSS and the small scripts. There is no framework, no package.json and no build step.
- `assets/` holds images (WebP/JPG), videos (MP4 + WebM, each with a poster JPG), the self-hosted IBM Plex Mono font, the favicon and `og-image.png`.
- `llms.txt` is a plain-text summary for AI agents. Keep it in step with the text on the page.
- The JSON-LD Person block and the meta, og: and twitter: descriptions in `<head>` must match the line on the landing page.
- Vercel deploys the `main` branch to the live site automatically, serving the files exactly as they are in the repo.

## Workflow (always follow this)

1. The working version lives only on Shalak's Mac, in this folder. Work and commit locally on `main`. Local commits are fine at any time.
2. GitHub holds only `main`. Don't push `dev` or any other branch, and don't create new branches on GitHub.
3. Never push anything to GitHub unless Shalak says "push it". Pushing `main` makes the site live on Vercel.

4. Preview locally: run `python3 -m http.server 8000` in this folder and open http://localhost:8000 in the Claude app's built-in browser pane. Show Shalak a screenshot there rather than asking them to open it themselves.
5. Check every change at desktop (about 1440px) and phone (375px) widths before saying it's done.
6. After a push, remind Shalak that Vercel takes a minute or two and a hard refresh may be needed.

The loop: edit here, commit locally, preview at localhost:8000, and when Shalak is happy and says "push it", run `git push origin main`. Vercel then publishes it to https://shalak.vercel.app/.

## Design decisions (don't undo these without asking)

### Landing page
- The landing graphic is built from Shalak's own SVG marks (logo, name, "// Product Designer", five icons). Keep it exactly as designed.
- The line under the icons reads "I do speech to design" (shown uppercase).
- The 2026 badge and the hfi certified badge were removed on purpose.
- The five icons are decoration: no labels, tooltips or links. No extra hero line under the graphic.
- The graphic sits centred on a full-height landing. On phones (560px and below) it scales as one piece and is 15% smaller: `--u: calc(min(1px, calc((100vw - 32px) / 380)) * .85)`.

### Arrow and scrolling
- The down arrow is plain white, sits 96px from the bottom, has a 44px tap area and no hover change.
- Clicking the arrow smooth-scrolls to the work.
- Scrolling is a regular page scroll: no snapping or slide animation between landing and content.
- The arrow fades out, and the header fades in (0.2s), once the bottom of the landing graphic leaves the top of the screen. Both reverse when scrolling back up.

### Header
- The header stays pinned to the top. Its mark is Shalak's SVG (viewBox 0 0 336 57), and clicking it scrolls to the top.
- The header has one button, Resume, made bigger on purpose: 36px tall with its label on desktop, a 44px icon-only button on phones. The Previous work button is hidden on purpose and kept in `index.html` as a comment so it can come back.
- On phones the header is compact: the logo and the Resume button sit on one row.

### Content page
- Focus outlines are removed globally. Shalak decided keyboard focus styling isn't needed.
- The feed has no heading and no divider above the first post, on purpose. Removed so the posts start straight after the header.
- Feed posts are in newest-first order by date (like X). Nothing is pinned to the top.
- The feed is laid out like X's timeline: a 680px column (wider than X's 600px on purpose, so posts look bigger) with thin side lines on desktop (none on phones), posts padded 12px top and bottom and 16px at the sides, a line under every post, 16px media corners.
- Post captions are hidden on purpose. Each caption stays in `index.html` as a comment so it can come back.
- There's no About section, on purpose. People can go to X for more about Shalak.

### Case study (FlowState)
- The case study card and its "Case study" heading were removed from the home page on purpose. The case study page itself stays in the code and still opens from the direct link /#case-flowstate.
- The case study slides in from the right at #case-flowstate, and the browser's Back button closes it.
- The knob-timer video is the cover. It also stays in the Exploration section next to its text and QR code.
- Below 900px the round back button sits in its own blurred navy strip, so it never covers text.
- "Get in touch" shows the email with a Resume link next to it.

### Other
- Google Analytics GA4 tag `G-8M95G13DRK` stays in `<head>`. Add no other third-party scripts.
- Never hide text with CSS, `<noscript>` or aria-hidden to feed agents or SEO.
- Colours: navy background `#16264E`, white text. Inter for body text, IBM Plex Mono 500 for the landing line.
