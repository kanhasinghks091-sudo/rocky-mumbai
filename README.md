# Rocky Mumbai VIP

A single mobile-first landing page that sends visitors to the Rocky Mumbai Telegram channel. It shows a gold-themed profile card, a 15-second countdown that redirects to Telegram on its own, a "Join VIP Channel Now" button, quick stats, trust badges and rotating "joined" pop-ups over an animated gold-dust background.

## Tech
- Plain HTML, CSS and JavaScript in `public/index.html`, with no build step
- Google Fonts, Font Awesome and canvas-confetti, all loaded from CDNs
- Hosted on Netlify (`netlify.toml` publishes `public/`)

## Run locally
Open `public/index.html` in a browser, or run `netlify dev` from the project root.

## Editing
- Telegram link: the `TELEGRAM_URL` constant and the button's `href`
- Countdown length: the `totalTime` constant (also update the starting `15` in the markup)
