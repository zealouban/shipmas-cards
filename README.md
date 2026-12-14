# Shipmas Cards 🎄

Make a beautiful Christmas card in a minute and share it with a link.
The recipient opens an envelope, flips the card, and reads your message —
then makes one back. No account, no backend: the whole card travels
inside the share link itself.

**Live:** https://shipmas-cards.vercel.app/

## How it works

1. Pick a template, customize it, write who it's for, your message, and your name.
2. Copy your personal card link (the card design is encoded in the URL).
3. They open the link, tap the wax seal, and flip the card over.
4. "Make your own card" sends them back to the editor — every card
   recruits its next sender.

## Features

- 6 built-in templates (Golden Fir, Stocking, Snowflake, Alpine Glow,
  By the Fire, Sugarplum) plus up to 9 of your own, saved locally.
- A real little design editor: 46 illustrated elements in 8 categories,
  up to 12 layers with drag / scale / opacity / reorder / undo, custom
  card color, background accents, and double-sided frames.
- 3 finishes — gold foil, holographic, embossed — with pointer-following
  light, drag-to-rotate 3D card with paper thickness, envelope opening
  animation, and snowfall.
- Editable front title with placement, size, and backing plate options.

## Tech

- Single static `index.html`, zero backend, zero runtime dependencies
  (fonts embedded), deploys anywhere static files are served.
- Card state: JSON → UTF-8 → base64url in the `?c=` parameter
  (Chinese, emoji and punctuation round-trip safely; malformed links
  degrade gracefully back to the editor; older card links still open).
- Mobile-first, touch + keyboard operable, respects
  `prefers-reduced-motion`.

Built for Merry Shipmas (NERDCONF) — Open Build + Nebius tracks.
