# Tip Calculator PWA

A Progressive Web App tip calculator — installable on any phone, works offline.

## Files

| File | What it does |
|------|-------------|
| `index.html` | The entire app — UI, logic, and styles |
| `manifest.json` | Tells the browser this is an installable app |
| `sw.js` | Service worker — makes the app work offline |
| `icon-192.png` | App icon (small) — add your own image |
| `icon-512.png` | App icon (large) — add your own image |

## Icons

You need two square PNG icons. The easiest way:
1. Go to https://favicon.io/favicon-generator/
2. Type "TC", pick a style, download
3. Rename the files to `icon-192.png` and `icon-512.png`

Or use any square image you like — just make sure it's 192×192 and 512×512 pixels.

## Deploy to Vercel (free)

1. Upload all files to a GitHub repository
2. Go to vercel.com → New Project → Import your repository
3. Click Deploy — done. Vercel gives you a live URL.

## Install on your phone

**iPhone (Safari only):**
1. Open your Vercel URL in Safari
2. Tap the Share button (square with arrow)
3. Tap "Add to Home Screen"
4. Tap "Add"

**Android (Chrome):**
1. Open your Vercel URL in Chrome
2. Chrome may show an install banner automatically — tap it
3. Or: tap the three dots menu → "Add to Home Screen"

## Customise the currency

In `index.html`, search for `€` and replace with your currency symbol (`$`, `£`, `kr`, etc.)
