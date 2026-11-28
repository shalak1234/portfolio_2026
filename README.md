# portfolio_2026

Shalak Bhavsar's portfolio: https://shalak.vercel.app/

## Two versions of the site

- **`dev`**: the working version. All changes go here first, so you can view and test them.
- **`main`**: the public version. Vercel publishes whatever is on `main` to the live site.

## Making a change

1. Open this folder in Claude Code and ask for the change. It's made on `dev`.
2. To view it on your computer, run `python3 -m http.server 8000` in this folder and open http://localhost:8000.
3. To view it on your phone, open the `dev` preview link that Vercel builds (Vercel → this project → Deployments).
4. When you're happy, say "push it". `dev` goes onto `main`, and the live site updates in a minute or two.

## What's in here

- `index.html`: the whole site, including its styles and scripts. There's no build step.
- `assets/`: images, videos, the font and the icons.
- `llms.txt`: a plain-text summary of the site for AI agents.
- `CLAUDE.md`: instructions and design decisions that Claude Code reads at the start of every session.
