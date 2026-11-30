# portfolio_2026

Shalak Bhavsar's portfolio: https://shalak.vercel.app/

## How changes go live

- Everything is worked on and committed locally on `main`, on Shalak's Mac.
- Nothing goes to GitHub until Shalak says "push it". Vercel publishes whatever is on `main` to the live site, usually within a minute or two.

## Making a change

1. Open this folder in Claude Code and ask for the change.
2. To view it on your computer, run `python3 -m http.server 8000` in this folder and open http://localhost:8000.
3. When you're happy, say "push it".

## What's in here

- `index.html`: the whole site, including its styles and scripts. There's no build step.
- `media/`: the logo, images, videos, the favicon and the link-preview image.
- `ascii/`: the jellyfish background (currently turned off), from ascii-animals by Stephen Zhang, MIT License.
- `llms.txt`: a plain-text summary of the site for AI agents.
- `CLAUDE.md`: instructions and design decisions that Claude Code reads at the start of every session.
