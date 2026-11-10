# AGENTS.md

## Architecture
- A static site with one self-contained page: `public/index.html` (inline CSS and JS). There's no framework, no package.json and no build.
- `netlify.toml` publishes the `public/` directory with an empty build command.

## Conventions
- Keep everything in the single HTML file unless the site grows to several pages.
- The Telegram invite URL appears twice: the `TELEGRAM_URL` constant and the CTA `href`. Keep them in sync.
- The countdown starts from the `totalTime` constant. The starting number in `#timerDisplay` must match it (it's currently 15).
- Third-party assets (fonts, Font Awesome, canvas-confetti) come from CDNs. `triggerConfetti` already guards against the confetti script failing to load.
