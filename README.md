# Flyy Highh — Corporate Travel Management

Above the Ordinary. Static site: homepage + 9 corporate retreat pages.
Design system: capsule nav, pill buttons, rounded cards, scroll reveals, unified motion easing.

## Structure
- `index.html` — homepage
- `retreats/*.html` — 9 destination pages
- `assets/hero-airport-terminal.mp4` — hero loop (857KB)
- `vercel.json` — clean URLs

## Images
Destination imagery is hotlinked Unsplash placeholders with graceful gradient fallbacks.
Final photography drop-in points (no layout changes needed — everything is object-fit:cover):
- `assets/abeer-arora.jpg` — founder (AA initials show until added)
- `retreats/images/hero/<destination>.jpg`
- `retreats/images/hotels/<destination>-01..03.jpg`
- `retreats/images/experiences/<destination>.jpg`

## Workflow
Push to `main` → Vercel auto-deploys to production.
