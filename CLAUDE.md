# Shalak Bhavsar's portfolio site

Live at https://shalak.vercel.app/. Owner: Shalak, product designer. Explain things to Shalak in plain words, not developer jargon.

## How the site is built

- One static page: `index.html` holds all markup, CSS and the small scripts. There is no framework, no package.json and no build step.
- `assets/` holds images (WebP/JPG), videos (MP4 + WebM, each with a poster JPG), the self-hosted IBM Plex Mono font, the favicon and `og-image.png`.
- `llms.txt` is a plain-text summary for AI agents. Keep it in step with the text on the page.
- The JSON-LD Person block and the meta, og: and twitter: descriptions in `<head>` must match the line on the landing page.
- Vercel deploys the `main` branch to the live site automatically, serving the files exactly as they are in the repo.

## Workflow (always follow this)

1. Work on the `dev` branch. Never commit straight to `main`.
2. Preview locally: run `python3 -m http.server 8000` in this folder and tell Shalak to open http://localhost:8000.
3. Check every change at desktop (about 1440px) and phone (375px) widths before saying it's done.
4. Push `dev` to GitHub so Vercel makes a preview link Shalak can open on a phone.
5. Only when Shalak explicitly says "push it": fast-forward `main` to `dev` and push. That makes it live. Never push `main` without that go-ahead.
6. After going live, remind Shalak that Vercel takes a minute or two and a hard refresh may be needed.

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
- On phones the header is compact, about 64px: the logo and the Resume and Previous work buttons sit on one row, and the buttons show icons only.

### Content page
- Focus outlines are removed globally. Shalak decided keyboard focus styling isn't needed.
- The feed heading is "From @Shalakkkk on X". The handle links to X, is underlined by default, turns white on hover and keeps its own capitalisation.
- The knob-timer post (Feb 12) is the first post in the feed.
- There's no About section, on purpose. People can go to X for more about Shalak.

### Case study (FlowState)
- The case study slides in from the right at #case-flowstate, and the browser's Back button closes it.
- The knob-timer video is the cover. It also stays in the Exploration section next to its text and QR code.
- Below 900px the round back button sits in its own blurred navy strip, so it never covers text.
- "Get in touch" shows the email with a Resume link next to it.

### Other
- Google Analytics GA4 tag `G-8M95G13DRK` stays in `<head>`. Add no other third-party scripts.
- Never hide text with CSS, `<noscript>` or aria-hidden to feed agents or SEO.
- Colours: navy background `#16264E`, white text. Inter for body text, IBM Plex Mono 500 for the landing line.
